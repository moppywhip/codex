# `/side` freeze investigation

## Symptom

Running `/side` in `codex` (TUI) freezes the client for several seconds.
The freeze is most pronounced after a long conversation: the longer the parent
thread, the longer the freeze. Typing, scrolling and frame redraws all stop
during the freeze and only resume once the side conversation is fully attached.

> Note: this analysis is against the upstream `openai/codex` tree
> (`/side` was introduced upstream and is not present in `moppywhip/codex`
> `main`). Files referenced below are paths in the upstream tree.

## Root cause

`App::handle_start_side` (`codex-rs/tui/src/app/side.rs`) runs on the main TUI
event loop. The loop is a single `tokio::select!` (`codex-rs/tui/src/app.rs`
around line 992) that interleaves:

* `app_event_rx` (internal events)
* `active_thread_rx` (thread events)
* `tui_events.next()` (keyboard / mouse / resize)
* `app_server.next_event()` (notifications from the app-server)

Whenever `handle_start_side` `.await`s, none of those branches run — so input
and frame redraws stop. The hot path looks like this:

```text
handle_start_side
 ├─ refresh_in_memory_config_from_disk_best_effort  (disk I/O, awaited)
 ├─ app_server.fork_thread(fork_config, parent_thread_id).await   ← dominant
 ├─ thread_inject_items(child, [boundary_prompt]).await
 └─ select_agent_thread_and_discard_side(child).await
```

`fork_thread` performs a JSON-RPC `thread/fork` against the in-process
app-server. On the server side (`thread_processor::thread_fork_inner`,
`codex-rs/app-server/src/request_processors/thread_processor.rs:2919`) it:

1. Loads the parent's stored thread *with* history
   (`read_stored_thread_for_resume(.., include_history=true)`).
2. Calls `fork_thread_from_history(...)` to materialize a new ephemeral thread.
3. **For ephemeral forks, builds `Thread.turns` from every rollout item
   via `populate_thread_turns_from_history` (line 3083).**
4. Returns a `ThreadForkResponse` whose `thread.turns` carries the entire
   parent transcript.

The TUI side then **throws those turns away** in
`App::install_side_thread_snapshot` (`codex-rs/tui/src/app/side.rs:488`):

```rust
pub(super) fn install_side_thread_snapshot(
    store: &mut ThreadEventStore,
    mut session: ThreadSessionState,
    _forked_turns: Vec<Turn>,
) {
    // The forked history remains available to the model through core state, but side
    // conversations should visually start at the side boundary.
    session.forked_from_id = None;
    store.set_session(session, Vec::new());
}
```

So for every `/side` invocation we pay for:

* Walking every rollout item and constructing `Turn` structs server-side
  (O(history) CPU)
* Allocating and copying that potentially-megabytes-large turn list
* Sending it across the in-process channel back to the TUI
* The TUI's `select!` loop sitting blocked on `.await` the entire time

…only to drop the result on the floor. In long conversations this is the
dominant component of the freeze.

The `ThreadForkParams` protocol already exposes an `exclude_turns` knob
(`codex-rs/app-server-protocol/src/protocol/v2/thread.rs:403`) that short-
circuits step 3 when set; the TUI just never sets it.

## Why "freezes especially in longer conversations"

`populate_thread_turns_from_history` and the resulting payload size are
linear in the rollout length. With 50–100 turns and large code/diff items
the response can easily reach several MB; with tens of MB of rollout the
TUI can be unresponsive long enough that users assume the client crashed.

Other awaits in `handle_start_side` (`thread_inject_items`,
`select_agent_thread_and_discard_side`) are essentially constant-time and
contribute negligibly to the freeze.

## Fix

Set `exclude_turns: true` on the fork that backs `/side`. The TUI already
discards the turns, so the response payload becomes a small thread-metadata
struct and the server skips the per-history-item turn construction.

The patch in `notes/fix-side-freeze.patch` introduces a dedicated
`AppServerSession::fork_thread_for_side` variant that wraps the existing
fork with `exclude_turns = true`, and routes `/side` through it. `/fork`
keeps the existing behavior because the regular fork flow does consume the
turns to re-render history in the new thread.

### Diff summary

* `codex-rs/tui/src/app_server_session.rs`: extract `fork_thread_inner`,
  expose `fork_thread_for_side` (sets `exclude_turns=true`).
* `codex-rs/tui/src/app/side.rs`: switch `handle_start_side` to the new
  helper.

### Why this doesn't fully un-freeze the UI

The fix removes the dominant cost (server-side turn construction +
serialization of the entire transcript). It does *not* change the fact
that `handle_start_side` runs on the main `select!` loop, so the rollout
read and the actual fork still happen synchronously from the TUI's POV.
A complete UI-responsiveness fix would dispatch the fork onto a spawned
task and re-enter the event loop via an `AppEvent`, with a transient
"starting side conversation…" status in the composer. That is a larger
refactor and is out of scope for this patch — the `exclude_turns` change
recovers the bulk of the wall-clock freeze in long conversations without
restructuring the event loop.

## Verifying

`cargo check -p codex-tui` (run from `codex-rs/`) exercises the changed
code paths. There is also an existing test
(`thread_fork_params_forward_instruction_overrides`) in
`app_server_session.rs` that demonstrates how `ThreadForkParams` is built
from the config; a parallel test asserting `params.exclude_turns == true`
when going through `fork_thread_for_side` would lock the behavior in.

## Reproducing

1. Start `codex` and have a long enough conversation that the rollout
   file is several hundred KB or more (long agent replies, tool outputs,
   diffs).
2. Type `/side`.
3. Observe that keypresses are not echoed for ~1–N seconds, frames are
   not redrawn, and the new side thread eventually appears.

After applying the patch, the same `/side` invocation completes
noticeably faster — proportional to the elimination of turn
construction/serialization.
