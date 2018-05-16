# `include-file`

Acts like an <code>[include](include)</code> of an unpublished [package
definition file](Package-definition-file).

The details of this are still considered experimental.  Interactions of
<code>[retrieve](retrieve)</code>s and [asset statements](Asset-statements) may
change.

# Syntax

    grammar v2
    config something
        include-file 'some path':config
    end

The path is required.  The config is optional; as per
<code>[include](include)</code>, it defaults to "default".

If the path is relative, it is relative to the location of the including
[package definition](Package-definition).  If [quoting](v1-grammar-quoting) is
necessary, the quotes go around the path only and not the config name.  For
absolute paths on Windows, quoting is required:

    grammar v2
    config something
        include-file 'C:/Some/Path/whatever.fig'
    end

Can also be specified on the [command-line](Command-line) via the
`--include-file` option.

Introduced in the [v2 grammar](v2-grammar).

# Publishing

Packages that use this statement cannot be published.

# Retrieves

Note that <code>[retrieve](retrieve)</code>s will not be triggered by
[environment variable statements](Environment-variable-statements) in [package
definition files](Package-definition-file) loaded by this statement because the
package is [unnamed](Named-vs-unnamed-packages).
