Changelog
=========

2.0.3
-----

Fix compatibility with Composer semver implementation:

* version starting with a `v` should be parsed without errors
* version containing `x` as version component should be accepting (alias of `*`)
* spaces between comparators and version number, should be supported (ex: `>=  1.0.0`)
* `^1.2.3` should match unstable versions like `1.2.3-beta` 
* `<1.2.3` should not match unstable version of `1.2.3`

Compatibility with PHP 8.6 is OK.

2.0.2
-----

Fix compatibility with PHP 8.4 and 8.5

2.0.1
-----

Fix compatibility with PHP 8.0 and 8.1

2.0.0
-----

- Operator classes are renamed and are autoloaded
- Break change: `Version::getNext*` methods return now Version objects
- New methods `Version::getNextStabilityVersion()` and `Version::getNextTailStabilityVersion()`
- Fix how comparison with wildcard version is done
- Fix compatibility with Composer constraints specifications
- Fix comparison with the `^` operator
- Fix `VersionRangeBinaryOperator::__toString()`

1.1.0
-----

- Fix conformance issue with semver 2.0, on '-alpha.1' vs '-alpha.beta'
- Support of secondaries versions
- Improve the parser: wildcard can be kept in the Version object
- Fix comparison with versions having wildcards

1.0.1
-----

- Fix support of extended version 1.2-3.4
- New serialization function, `VersionComparator::serializeVersion2()`, to support more version syntax

1.0
---

Initial release
