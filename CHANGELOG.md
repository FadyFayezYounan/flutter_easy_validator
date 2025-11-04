## 0.0.6

### Features
- **Added `call()` method to validators**: Validators can now be used as callable objects without explicitly calling `.validate`. This provides cleaner, more concise code.
  - Before: `validator: EasyValidator.required().validate`
  - After: `validator: EasyValidator.required()`
  - Fully backwards compatible - existing code continues to work

### Improvements
- **Enhanced code quality**: Added comprehensive strict linting rules following Dart/Flutter best practices
- **Improved package metadata**: Added repository, issue tracker, and documentation links to pubspec.yaml
- **Better documentation**: Enhanced README with call method usage examples and updated feature list
- **Package description**: Improved description for better discoverability on pub.dev

## 0.0.5

- update `README.md` with more details.

## 0.0.4

- update `README.md` with more details.

## 0.0.3

- add value equality.

## 0.0.2

- update `README.md` with more details.

## 0.0.1

- Initial release.
