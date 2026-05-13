# Vim Development Guide

## Cursor Cloud specific instructions

This is the Vim 8.1 source code (C, autotools build system). No package managers, no Docker, no external services.

### Build

```bash
cd /workspace/src
./configure --with-features=huge --disable-gui --enable-fail-if-missing
make -j$(nproc)
```

The update script already runs `make -j$(nproc)` from `src/`, which will invoke `./configure` automatically if needed and then compile. After a clean build, the binary is at `/workspace/src/vim`.

### Running Vim

```bash
/workspace/src/vim              # interactive terminal mode
/workspace/src/vim --not-a-term -u NONE  # non-interactive / scripting mode
```

### Tests

Tests live in `src/testdir/`. Two styles exist:

- **New-style (VimScript):** `make test_<name>.res` (e.g., `make test_options.res`)
- **Legacy (in/ok):** `make test1.out`, `make test2.out`, etc.
- **Full suite:** `cd src && make test` (can take 30+ minutes)
- **Subset of new-style:** `cd src/testdir && make test_assert.res test_expr.res`

Some tests (e.g., `test_channel`, `test_autocmd`) can be slow (~2+ minutes) due to timeouts and network operations. For quick validation, prefer `test_options`, `test_assert`, `test_expr`, `test_bufline`, `test_cursor_func`.

### Lint / Static Analysis

There is no separate linter step. Compiler warnings serve as the lint mechanism. Build with:
```bash
make -j$(nproc) CFLAGS="-g -O2 -Wall -Wextra"
```

### Key gotchas

- The top-level `Makefile` delegates to `src/Makefile`. Most build commands should run from `/workspace/src/`.
- `./configure` is auto-invoked by `make` if `auto/config.mk` doesn't exist.
- If you change `configure.ac`, regenerate with `make autoconf` (requires `autoconf` package).
- Build artifacts (`objects/`, `vim` binary, `auto/`) are all inside `src/`.
- Tests must run from `src/testdir/` specifically (relative paths matter).
- The `--not-a-term` flag is required when running Vim non-interactively in scripts/CI.
