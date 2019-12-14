# Release Notes

Documentation of major additions and changes. Not intended to include all bug fixes

## 0.3.0

* Add str.format() support for `$echo`
* Add TLS support
* Make `$rm` and `$inspect` use `match_function()` allowing any valid command trigger to be used
* Make parent function matching use `match_function()` where any input specified overrides the function input
* Add `T9_MATCH_CAPTURE_` environment variables providing access to repeating subpatterns
* Defined formal schema for configuration

## 0.2.0

* Adds exec server and removes explicit dependency on Docker
* Add `docker-compose` orchestrations
* Switch to Alpine base image and replace `$apt-get` with `$apk`.

## 0.1.0

Initial release