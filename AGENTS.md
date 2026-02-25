# Flutter Framework

## Cursor Cloud specific instructions

This is the Flutter SDK framework repository (`flutter/flutter`). It is a Dart-only project (no npm/pip). The `bin/flutter` CLI bootstraps itself on first run by downloading the Dart SDK and engine artifacts.

### Key paths

- `bin/flutter` — CLI entry point (add `bin/` to `PATH`)
- `packages/flutter/` — Core framework (widgets, Material, Cupertino, rendering, etc.)
- `packages/flutter_tools/` — The `flutter` command-line tool
- `packages/flutter_test/` — Testing utilities
- `examples/hello_world/` — Minimal sample app
- `dev/` — CI tooling, benchmarks, integration tests

### Running commands

All commands use the repo-local `flutter` (not a system-installed one):

```bash
export PATH="/workspace/bin:$PATH"
```

### Lint / Analyze

```bash
# Analyze the framework library (clean, no issues expected)
dart analyze packages/flutter/lib

# Full package analysis (includes test_private which has known dependency issues)
flutter analyze packages/flutter
```

### Tests

```bash
# Run specific test files
cd packages/flutter && flutter test test/widgets/basic_test.dart

# Run a test directory
cd packages/flutter && flutter test test/material/

# Run hello_world example tests
cd examples/hello_world && flutter test
```

### Building and running

Flutter Web is the only target available in this headless Linux environment (no Android SDK, no physical device). Enable web and build:

```bash
flutter config --enable-web
cd examples/hello_world && flutter build web --no-pub
```

### Gotchas

- Golden image tests (`Inconsequential golden test` etc.) fail locally because golden files are managed by CI infrastructure. This is expected.
- The `test_private/bin/test_private.dart` file shows analysis errors for a missing `process_runner` dependency. This is a known issue in the repo's test infrastructure, not a setup problem.
- The first `flutter` invocation downloads ~225 MB of Dart SDK + engine artifacts; subsequent runs are cached.
- Always run `flutter` and `dart` from `bin/` in this repo — do not use any system-installed Flutter.
