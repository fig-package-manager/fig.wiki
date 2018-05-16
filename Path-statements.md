# Path statement

An [environment variable statement](Environment-variable-statements) that
specifies a value to be **prepended** to a `PATH`-like variable, e.g.
`CLASSPATH` for Java.  Does not include the delimiter within the variable, just
the component value.  There are three synonymous names for this statement:
<code>[add](add)</code>, <code>[append](append)</code>, and
<code>[path](path)</code>.  Can also be specified by the `--add` option on
the command-line.

Again, despite the various names for this operation, all of them result in
prepending the value to the variable.

Component values are subject to [expansion](Variable-expansion).  If expansion
occurs, <code>[retrieve](retrieve)</code> statements may be activated.

Contrast with the <code>[set](set)</code> statement.

At the present time, there is no way to append a value to a path variable.

# Syntax

In a [package definition file](Package-definition-file):

    config something
        add VARIABLE=value
    end

On the [command-line](Command-line):

    fig --add VARIABLE=value ...

The value cannot be empty.

Full syntax details in [environment variable
statements](environment-variable-statements), but there are additional value
restrictions in the [v0 grammar](v0-grammar): no whitespace, semicolons,
colons, quotes (single or double), less-than signs, greater-than signs, or pipe
symbols are allowed in the value.

# Use

This is used to build up a `PATH`-like variable.  Each occurrence prepends a
new segment to the variable.  Given a configuration like

    config something
        add    VARIABLE=foo
        append VARIABLE=bar
        path   VARIABLE=baz
    end

the final value of `VARIABLE` would be "`baz:bar:foo`". (On Unix-like systems;
on Windows, the values would be semicolon delimited.)
