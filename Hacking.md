# Hacking on Circe


## Release Process

- Run `build.sh release`
- Re-check version numbers
- Push tags via `git push --tags`
- Upload release/circe-X.Y.tar.gz via
  https://github.com/jorgenschaefer/circe/downloads
- Upload circe-X.Y.tar, lui-X.Y.tar, tracking.el and lcs.el via
  http://marmalade-repo.org/
- Only once _any_ `circe*` files change, add `" devel"` to the
  `circe-version` variable in `circe.el.
- Only once _any_ `lui*` files change, add `" devel"` to the
  `lui-version` variable in `lui.el.

## Emacs Compatibility

Circe should _work best_ on the current major release of Emacs. It
should _work at all_ with the last major release of Emacs.

As of 2012-10-11, this means:

* Emacs 23 should be able to run Circe without errors. Some defaults
  might be weird or non-functional, but those should be noted in the
  documentation.
* Emacs 24 (release) should work flawlessly and have sane defaults.
  This is the main concern.
* Emacs bzr should also work, but this is the least concern of the
  three.

Older versions (22 and earlier) are simply not relevant to Circe
anymore.


## Extension Modules

To extend Circe for other purposes than those features in the core you
have to write an extension module.

There are only few requirements for extension modules. A hypothetical
`grovel` module should be provided in a `circe-grovel.el`
file. This file needs to provide the `circe-grovel` feature, and
two commands, named `enable-circe-grovel` and
`disable-circe-grovel`. What those commands do is up to you.

It is also advisable that the enable function be annotated with an
autoloads line.

The extension modules should not use minor modes. When a number of
modules are loaded, any major mode help buffer is croweded with those
useless minor modes which add no information. The enable/disable
convention of Circe does not clutter the minor mode list.
