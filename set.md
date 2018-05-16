# `set`

An [environment variable statement](Environment-variable-statements) that
specifies the full value of a variable, unlike [path
statements](Path-statements).  Can also be specified on the
[command-line](Command-line) via `--set`.

Values are subject to [expansion](Variable-expansion).  If expansion occurs,
<code>[retrieve](retrieve)</code> statements may be activated.

# Syntax

In a [package definition file](Package-definition-file):

    config something
        set VARIABLE=value
    end

On the [command-line](Command-line):

    fig --set VARIABLE=value ...

The value can be empty.

Full syntax details in [environment variable
statements](environment-variable-statements).
