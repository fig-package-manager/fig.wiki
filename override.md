# `override`

Resolves package version conflicts in [included](include) packages.

Say you've got a "base-dependency" package.  Then, in the [package definition
file](Package-definition-file) for "middle-dependency-a" you have

    config default
        include base-dependency/1.2.3
    end

And in the [package definition file](Package-definition-file) for
"middle-dependency-b" you have

    config default
        include base-dependency/3.2.1
    end

Finally, in the [package definition file](Package-definition-file) for the
package you're working on you've got

    config default
        include middle-dependency-a
        include middle-dependency-b
    end

This will produce a conflicting requirement on "base-dependency".  Resolve this
by specifying one version to override any inclusion anywhere below the current
config

    config default
        override base-dependency/golly-gee-willikers-version
        include middle-dependency-a
        include middle-dependency-b
    end

# Syntax

    config something
        override package/version
    end

The `package/version` is specified as a [package
descriptor](Package-descriptor) where the config portion is not allowed.  No
quoting or escaping of the descriptor is allowed.

Can also be specified on the [command-line](Command-line) via the `--override`
option.

There is no difference in syntax between [grammar versions](statements).
