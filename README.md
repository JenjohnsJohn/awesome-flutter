# awesome-flutter

Curated Flutter packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [flutter_bloc](https://pub.dev/packages/flutter_bloc) | Model explicit checkout events and states | `flutter pub add flutter_bloc` |
| [flutter_riverpod](https://pub.dev/packages/flutter_riverpod) | Scope dependencies and replace them in tests | `flutter pub add flutter_riverpod` |
| [go_router](https://pub.dev/packages/go_router) | Map deep links to declarative routes | `flutter pub add go_router` |
| [dio](https://pub.dev/packages/dio) | Cancel stale requests and intercept responses | `flutter pub add dio` |
| [drift](https://pub.dev/packages/drift) | Observe typed SQLite queries | `flutter pub add drift` |
| [mocktail](https://pub.dev/packages/mocktail) | Stub an external service | `flutter pub add mocktail` |

## Evaluation exercise

Resume a checkout after a deep link. Compare explicit events with provider overrides and measure unnecessary rebuilds.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
