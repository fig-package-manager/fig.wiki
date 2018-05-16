# Environment variable statements

Statements used to modify the runtime environment and to trigger file retrieval
are <code>[set](set)</code> and [path statements](Path-statements).

All are subject to [expansion](Variable-expansion).  If expansion occurs,
<code>[retrieve](retrieve)</code> statements may be activated.

The general syntax in a [package definition file](Package-definition-file) is

    keyword VARIABLE=value

On the [command-line](Command-line), the syntax is

    fig --keyword VARIABLE=value ...

No whitespace is allowed around the equals sign.  The value cannot be empty for
[path statements](Path-statements).

The allowed characters in the variable name are the alphanumerics plus
underscore, similar to most Unix shells.

No whitespace is allowed around the equals sign.

For the command-line, note [command-line quoting](Command-line-quoting).

For package definition files, in the [v0 grammar](v0-grammar), the value cannot
contain quotes (single or double) or whitespace.  [Path
statements](Path-statements) have additional value restrictions in the [v0
grammar](v0-grammar).

    grammar v0

    config something
        set A=
        add B=@/path
        set C=\@/whatever   # At sign escaped, will not be expanded.
    end

In the [v1 grammar](v1-grammar) and later, the value follows standard [quoting
and escaping](v1-grammar-quoting) rules; the variable name and equals sign may
not be quoted.  The at sign ("@") is considered a metacharacter due to
[expansion](Variable-expansion).

    grammar v1

    config something
        set A=
        set B=""
        add C=' '
        set D="@/some path"     # At signs in double quotes are expanded.
        add E="\@/not expanded" # At sign escaped, will not be expanded.
        set F='@/not expanded'  # At signs in single quotes are not expanded.
    end
