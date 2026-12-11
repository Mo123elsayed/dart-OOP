# Dart OOP practice

A small Dart console project I used to practise object-oriented Dart. It is a set of commented examples, not an application: each concept gets a few lines you can run and read.

![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

## What's inside

`bin/dart_oop.dart` covers the core language pieces:

- **Function parameters**: required positional, optional positional (`[int? j]`), optional named (`{int? j}`) and required named (`{required int j}`).
- **Abstract class as an interface**: `SocialMedia` declares `getPosts`, `deletePost` and `createPost`, and `SocialMediaImpl` implements them against an in-memory list of posts.
- **Constructor injection**: `Uirendering` receives a `SocialMedia` and calls it, so the UI layer does not depend on the concrete implementation.
- **Mixins**: a `Manager` mixin with a `position` field and a `manage()` method, mixed into `Developer` which extends `Employee`.
- **Futures**: the `SocialMedia` methods return `Future<String>`, showing async method signatures in an interface.

`bin/features/transactions/bankAccount.dart` is a small class with **getters and setters that validate**:

- `deposit` only accepts positive amounts.
- `withdraw` checks for positive amounts, sufficient funds, and prints a message when a rule fails.
- `getBalance` exposes the private `_balance` read-only.

## Tech stack

Dart, plus `package:args` from the default console template (imported, not used in the examples yet).

## Run locally

### Requirements

- Dart SDK installed (`dart --version`).

```bash
git clone https://github.com/Mo123elsayed/dart-OOP.git
cd dart-OOP
dart pub get
dart run bin/dart_oop.dart
```

The output is printed to the console; there is no UI and no input.

## Author

Mohamed Elsayed — Junior Flutter Developer

- Portfolio: [mo123elsayed.github.io/my-portofolio](https://mo123elsayed.github.io/my-portofolio/)
- Email: muhammed.elsayed.usc@gmail.com
