# Base package

All operations involving packages have a base package, the root of the
dependency tree that is being worked on.  (Operations not involving packages
are things like `--list-local` and `--list-remote`.)

# Source

The base package comes from a local [file](Package-definition-file), the
[command-line](Command-line) or from a repository; this determines whether the
package is [named or not](Named-vs-unnamed-packages).

With the exception of publishing commands, if a [package
descriptor](package-descriptor) is specified on the command-line, the base
package comes from the repository and thus the package is "named".  E.g. if you
run

    fig foo/v1.2.3 -- echo foo

then the "foo" package from the repository is used as the base package,
**regardless of whether there is a `package.fig` or `application.fig` file in
the current directory or not**.

If publishing (`--publish` or `--publish-local` is specified on the
[command-line](Command-line)), then the [package
descriptor](package-descriptor) is the name to publish to; the base package
comes from the filesystem or other command-line options and is
[unnamed](named-vs-unnamed-packages).

# From a file

For a command like

    fig -- echo foo

the base package is the contents of the `package.fig` or `application.fig` file
in the current directory, if it exists.  If there is no file by that name, than
an empty base package is created in memory.  (This allows options like `--set`
and `--include` to work.)

Similarly,

    fig --nofile -- echo foo

creates an empty, in-memory base package.

As an alternative to `package.fig`/`application.fig`, you can specify the
[file](Package-definition-file) the base package comes from:

    fig --file different.fig -- echo foo

For any of these, the base package is [unnamed](Named-vs-unnamed-packages).

# From the command-line

If you are publishing (`--publish` or `--publish-local`), you can use `--set`,
`--add`, `--override`, `--include`, `--archive`, and `--resource` to define the
base package.

If you are not publishing, the base package will come from a file or a
descriptor, but the `--set`, `--add`, `--include`, and `--override` options
will be applied after the base package is loaded.

# From a descriptor

You can specify a package from the repository using a [package
descriptor](Package-Descriptor) (as long as you aren't using `--publish` or
`--publish-local`):

    fig some-package/a-version -- echo foo

In this case, the base package has a [name](Named-vs-unnamed-packages).

# Specifying the config

In all the examples above, the "default" <code>[config](config)</code> will be
applied.  If you wish to use a different `config` (or are forced to because
there is no "default" `config` in the base package), you can specify that via
`--config` for base packages from files:

    fig --file different.fig --config non-default -- echo foo

or include the config in the package descriptor:

    fig some-package/a-version:non-default -- echo foo
