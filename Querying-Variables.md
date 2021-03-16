# Querying Fig Net Effects

If you've got a long chain of dependencies of packages, it can be challenging
to figure out the full effects on the environment.

# `--get VARIABLE`

Emits the net value of a single variable, e.g.

    fig --get LD_LIBRARY_PATH

Since [path variables](Path-statements) are aggregate values, it can be hard to
get at single components of them.  One trick is to suppress includes and select
the config that manipulates the variable.  Given a package containing

    config something
        ...
        add CLASSPATH=@/lib/foo.jar
        ...
    end

one could get at that single value via

    fig --config something --suppress-all-includes --get CLASSPATH

In a similar vein, one could look at values up to only direct dependencies,
e.g.

    fig --suppress-includes-beyond-package-depth 2 --get CLASSPATH

Given package `beta/1.2.3`

    config default
        include :something
    end

    config something
        path CLASSPATH=beta.jar
    end

and package `alpha/1.2.3`

    config default
        include :whatever
        include beta/1.2.3
    end

    config whatever
        path CLASSPATH=alpha.jar
    end

and an `application.fig` file

    config default
        path CLASSPATH=base.jar
        include alpha/1.2.3
    end

then, running

    fig --get CLASSPATH

will give `beta.jar:alpha.jar:base.jar` and running

    fig --suppress-includes-beyond-package-depth 2 --get CLASSPATH

will give `alpha.jar:base.jar`.

The value of `2` comes from there being 3 packages involved.  The 0th one is a
synthetic package created internally by Fig to represent the command-line; the
1st one is the `application.fig` file, and the 2nd one is the `alpha/1.2.3`
dependency.  The 3rd level is the suppressed `beta/1.2.3` package.

Note that traversal of `config` blocks within a package do not count towards
the package depth restriction by `--suppress-includes-beyond-package-depth`.

# `--list-variables`

This gives you the environment variables and their values that Fig
adds/overrides from the environment variables inherited by the invoking program
(e.g. shell, `cron`, etc.).

Say you've got package A that looks like

    config default
        set FOO=from_a
        set BAR=from_a

        include B/1.2.3
    end

and package B that looks like

    config default
        set BAR=from_b
    end

then running

    fig --list-variables A/1.2.3

will give you

    BAR=from_b
    FOO=from_a

Note that the output of `--list-variables` _only_ includes variables that Fig
actually changes.  If you want to see the net environment produced by Fig,
including variables inherited by Fig itself, do something like this:

    fig ... -- printenv | sort

# Tracing where values come from

If you want to figure out where values are coming from or all possible values,
you can add
<code>[--list-tree/--list-all-configs/--yaml/--json/--graphviz](Querying-Deeper)</code>
to `--list-variables`.
