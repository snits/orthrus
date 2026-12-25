# Project Instructions for AI Agents

This file provides instructions and context for AI coding agents working on this project.

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

## Session Completion

**When ending a work session**, complete the steps below.

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Land finished work by pull request** - Do the work on a branch and commit it there. After `/verify-branch` passes, push that branch and open a pull request. Jerry merges it. Ask Jerry before any other push, and never push to `main` without his permission.
5. **Clean up** - Remove worktrees and branches whose work has landed. Keep the ones behind an open pull request.
6. **Verify** - All changes are committed. Report anything that is not pushed.
7. **Hand off** - Provide context for next session
<!-- END BEADS INTEGRATION -->


## PROJECT SCALE CONTEXT

- Small open-source Rust crate (~500 lines, single maintainer), published at github.com/snits/orthrus
- Consumers: Jerry's own game projects (phoenix, alpha-prime) plus any external crates.io users after publish
- Keep it small and pragmatic: minimal API surface, no speculative features, the `TestableApp` trait stays minimal
- Process overhead: lightweight — TDD and code review, no enterprise ceremony

## Build & Test

```bash
cargo test --features kittest              # headless widget tests (no GPU)
xvfb-run -a cargo test --features visual   # visual regression tests (needs display server)
UPDATE_SNAPSHOTS=1 cargo test --test <t>   # regenerate reference images
```

CI uses Xvfb + Mesa llvmpipe for deterministic rendering. Determinism is Mesa/LLVM-version-pinned — treat the software-renderer version as part of the golden-image identity.

## Architecture Overview

Dual-headed test harness for macroquad+egui apps. Both heads share the `TestableApp` trait (`build_ui(ctx, &mut state)` — UI as a pure function of state):

- **kittest head** (`src/harness.rs`) — headless widget testing via egui_kittest; behavior, clicks, state assertions
- **visual head** (`src/visual.rs`) — frame capture + tolerant image comparison inside macroquad's event loop; rendered appearance

The heads are independent by design: macroquad owns the event loop for visual tests, kittest runs headlessly. A Bevy visual head is spike-proven (bead orthrus-gt4, `.scratchpad/20260609-bevy-integration-feasibility.md`) but deliberately deferred until a Bevy-rendering consumer exists.

## Conventions & Patterns

### Bridging the heads: state injection

The heads cannot be combined in one test — you can't click a widget with kittest and then assert on the rendered frame. When a test wants "after interaction X, the render looks like Y", split it at the state boundary:

1. **kittest test** proves the interaction produces the state: click "Increment", assert `state.count == 1`.
2. **visual test** constructs that post-interaction state directly and snapshots the render:

```rust
let mut state = MyApp::new_test_state();
state.count = 1; // inject the state the kittest test proved the click produces
// render + capture_frame + compare_images as usual
```

Because `build_ui` makes the UI a pure function of state, injecting the post-interaction state is equivalent to having performed the interaction. The state value is the contract between the two tests — if the two heads ever disagree, one of the two tests is pinning the wrong state.

### Head selection

- Widget behavior (clicks, state changes, accessibility) → kittest
- Native scene content rendered by macroquad (layout, colors, regression) → visual
- Pure-egui pixels do NOT need the visual head — egui_kittest's wgpu snapshot support already covers that. The visual head earns its keep only for native (non-egui) scene content.
