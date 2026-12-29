# Agent Instructions

This project uses **kata** for issue tracking. Run `kata quickstart` at session start for the full agent contract.

Track all project work in kata, not in markdown TODO lists.

## Quick Reference

```bash
kata ready --agent                       # Find available work
kata show <ref> --agent                  # View issue details
kata claim <ref> --as <unique-actor>     # Claim work; agents sharing a name can both "claim" one issue
kata comment <ref> --body "..."          # Add a comment
kata close <ref> --done --message "..." --commit <sha>   # Complete work
```

## Non-Interactive Shell Commands

**ALWAYS use non-interactive flags** with file operations to avoid hanging on confirmation prompts.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

**Use these forms instead:**
```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**Other commands that may prompt:**
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var

## Session Completion

**When ending a work session**, complete the steps below.

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Land finished work by pull request** - Do the work on a branch and commit it there. After `/verify-branch` passes, push that branch and open a pull request. Jerry merges it. Ask Jerry before any other push, and never push to `main` without his permission.
5. **Clean up** - Remove worktrees and branches whose work has landed. Keep the ones behind an open pull request.
6. **Verify** - All changes are committed. Report anything that is not pushed.
7. **Hand off** - Provide context for next session
