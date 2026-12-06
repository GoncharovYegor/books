# FLibrary (books) — working rules

C++23 / Qt 6 e-book cataloguer: desktop app `FLibrary` and the OPDS/web server `opds`, on shared libraries in `src/home`
and the `src/ext/foundation` (books-fnd) and `src/ext/scripts` submodules. Follow the surrounding C++/Qt code and the
repo's `.clang-format`; style rules written for other projects (for example C naming rules in a personal CLAUDE.md) do
not apply here.

## Code map (read this before exploring)

- Modules (`*.cmake` per folder, `AddTarget` helper in `src/ext/scripts/cmake/target.cmake`): apps `FLibrary`
  (`src/home/flibrary/app`) and `opds` (`src/home/tool/opds`); libraries `gui`, `gutil`, `logic`, `inpx`, `genre`,
  `joke`, and in the foundation submodule `util`, `zip`, `dbfactory`/`dbsqlite`, `settings`, `network`/`rest`,
  format wrappers `flicu`/`fljxl`/`flidjvu`/`flipdf`, base `fnd`/`flint`/`logging`/`platform`/`ver`.
- Start-up sequence: `src/home/flibrary/app/main.cpp` (DI via `DiLogic`/`DiUi`/`DiGUtil`, translators, migrator check,
  `ITaskQueue::Execute`, `IMainWindow::Show`; restarts in-process on `Global::RESTART_APP`). `opds`: `tool/opds/main.cpp`.
- Data: INPX + archives → `inpx/inpx.cpp` (parser) → per-collection SQLite DB → `logic/data` (`DataProvider`,
  `NavigationQueryExecutor`, `BooksTreeGenerator`) → `logic/model` → `gui/TreeView.cpp`. Book contents are read from the
  archives on demand (`logic/Annotation/ArchiveParser.cpp`, `AnnotationController.cpp`).
- One shared SQLite connection (`logic/database/DatabaseController.cpp`); each `Query` holds its mutex while alive.
- HTTP server: `tool/opds/Server.cpp` (routes, `Authorization`, `RunRequest` lock), requesters in `tool/opds/requester`
  (OPDS `Requester`, web-app JSON `ReactAppRequester`, book bytes `NoSqlRequester`); web UI is the `src/ext/ReactApp` submodule.
- Settings: QSettings, `~/.config/HomeCompa/FLibrary.conf` (or `FLibrary.ini` beside the binary in portable mode).
  The navigation mode (`ui/Navigation\Mode`) is global, not per collection.

## Build

- GCC 14 or newer (`CC=gcc-14 CXX=g++-14`), Conan 2, Qt 6.10+ (with HttpServer, WebSockets, ImageFormats). Release in `build/`, Debug in `build-debug/` (VS Code tasks "FLibrary: configure/build" and "(debug)").
  Configure (adjust the Qt path to your installation):
  `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DQt6_DIR=<qt-prefix>/lib/cmake/Qt6 -DNPM_EXECUTABLE=$(which npm) -DCPACK_GENERATOR=TXZ -DCMAKE_EXPORT_COMPILE_COMMANDS=ON`
- The first configure builds all Conan dependencies from source and is memory-hungry: lower `--parallel` (and Conan's
  `tools.build:jobs`) if the machine runs short of RAM.
- The build compiles `7z.so` from the 7-Zip submodule into the build's `lib/` (foundation `zip/zip.cmake`), with `make`
  and one job per CPU whatever `--parallel` says; it needs an assembler that knows the SHA-512 instructions, or gcc-12.
- Debug builds keep symbols; everything else is stripped (`CMakeLists.txt`).
- Optional, and used by the VS Code configure tasks: ccache and mold (`apt install ccache mold`). Add
  `-DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache` and `-DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=mold`
  (also `_SHARED_` and `_MODULE_LINKER_FLAGS`; CMake 3.28 has no `CMAKE_LINKER_TYPE`). Switching an existing build folder
  over changes every command line, so its next build recompiles everything once.
- Memory, not CPU, limits parallel jobs. `ut_logic` (and `LogicFactoryTest.cpp` in Debug) needs 1.2–3.3 GB per compile:
  build the apps first (`--target FLibrary opds`), then `ut_logic gui_tests` with few jobs, then the rest.
- `.clang-format` needs clang-format 21 or newer (older versions reject the file; `pipx install clang-format` gives a
  current one). About 100 files already drift from the style on `develop`; do not mass-reformat. Format only changed
  lines: `git clang-format origin/develop -- <files>`.

## Run

- Start the apps with `./run.sh` (`--debug` for build-debug, `--opds` for the server). It sets `LD_LIBRARY_PATH`/`ICU_DATA`
  and, when started from a snap-packaged VS Code, removes the GTK/GSettings variables the snap leaks (they make GTK abort).
- Do not test against your real settings in `~/.config/HomeCompa`; use a temporary `XDG_CONFIG_HOME`.

## Test

- After changes, run on `build` (and on `build-debug` when asserts matter):
  `src/home/tool/opds/test/http_test.sh build`, `src/home/flibrary/test/gui_startup_test.sh build`, `ctest --test-dir build --output-on-failure`.
- Also run `python3 tools/check_exported_symbols.py build` (no third-party symbol exports) and
  `python3 tools/find_contextless_timers.py src` (new deferred calls need a context object). See `tools/README.md`.
- Every bug fix gets a test, and the test must fail without the fix: check it against the old code before calling it done.
- Tests are isolated: own `XDG_CONFIG_HOME`, and a short `TMPDIR` (the server's control socket path must stay under 108 bytes).
  The OPDS server bans a client for a minute after a request to an unknown route; keep such requests last in a test.
- GUI tests (`src/home/flibrary/test/gui/GuiTests.cpp`) build the real DI container in-process. Registrations capture the
  container variable by reference, so it must outlive the container (see `BuildContainer`).
- The Debug build asserts when code reads a query column the result does not have (sqlite would return an empty value):
  run the GUI suite on `build-debug` after changing a query or the code that reads it.
- After changes to threading, memory handling or the HTTP server, run `tools/run_sanitizers.sh build-asan` (and `build-tsan`);
  see `tools/README.md` for the sanitizer builds. Check a package with `python3 tools/check_package.py <tar.xz>`.
- The test library is generated by `src/home/tool/opds/test/make_fixture.py`; its comments say which book covers which case.
  A navigation mode appears only when it has at least two values, so new modes need two values in the fixture.

## Code rules

- Request values never go into SQL text: bind them, or validate them strictly (integer ids, plain genre codes).
- Every route that serves library data goes through `Server::Impl::Authorization`. Credentials never appear in logs.
- HTTP requests run on worker threads. They must not touch main-thread objects (collections, `AnnotationController`)
  directly: use `AnnotationControllerObserver::Request` and the exclusive path in `RunRequest`.
- Every `QTimer::singleShot` / deferred call that touches an object passes that object as its context.
- A database task's result runs later on the main thread, possibly after the main window was rebuilt or closed: one that
  touches an object checks a weak life token first (see `DataProvider`) or keeps the object alive (`shared_from_this`).
- Shared libraries must not re-export statically linked third-party libraries: keep `-Wl,--exclude-libs,ALL` (Linux), and
  the matching DjVuLibre settings in the Conan profiles.
- A query that can legitimately return no rows is checked with `Eof()`, not `assert`.

## Git

- Branch off `develop`. Without write access to the upstream repositories, push to your own forks of `books`, `books-fnd`
  and `scripts`, and open pull requests from there.
- Submodule changes: commit on a branch inside the submodule, push it before the main repo, then `git add` the submodule
  in the main repo. Keep the fork names `books-fnd` and `scripts`: `.gitmodules` uses relative URLs. Merge the submodule
  pull requests first; after a squash merge, update the submodule reference to the merged commit.

## Working with Claude Code here

- Use the code map above instead of exploring the tree; point at files and lines, and paste exact error text.
- Keep one area per session with a clear done criterion, and record open work in the session's notes or memory.
