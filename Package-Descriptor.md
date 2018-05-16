# Package Descriptor

Both in a [package definition file](Package-definition-file) and on the
[command-line](Command-line), there is a need to refer to packages and their
configurations.  This is done via package descriptors.

A descriptor is of the form "package/version:config".  Which components are
required or disallowed depends upon the operation; in all cases, a version
cannot be specified without a package.  If the version is not necessary, then
the slash is left off.  If the config is not necessary, the colon is left off.

The characters for all three components are restricted to alphanumerics,
underscore, hyphen, and period.  A component cannot consist solely of a single
or a double period.

Since versions are free-form, Fig has no concept of version ordering.  It is
not possible to ask whether one version of a package is greater than another.
Version equality is the only possible comparison.

Examples of valid package descriptors:

    package
    package/version
    package:config
    package/version:config
    :config
    foo.bar-/v1-2_:WHOOPIE.
    -3-/.2.:_1_
    3/2:1
