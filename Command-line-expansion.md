# Expansion of "@" and "@package" in commands

All arguments of a command to be run, either from Fig's
[command-line](Command-line) or a <code>[command](command)</code> statement are
subject to "@package" and "@" expansion.  Anywhere in an argument that an at
sign followed by a valid package name is found, the directory for that package
will be substituted.  Additionally, the same ["@" expansion done on
variables](Variable-expansion) is performed on the components of a command.

For either the command-line

    fig -- echo 'foo@somepackage/bar'

or simply running `fig` with a [base package](Base-package) containing

    grammar v0
    config default
        command "echo foo@somepackage/bar"
    end

the output will look like the expansion of `foo$FIG_HOME/.../somepackage/bar`.

At signs can be escaped via backslashes, e.g.

    fig -- echo 'foo\@something/bar'

or by using the [v1 grammar](v1-grammar) or later and [single
quoting](v1-grammar-quoting).

    grammar v1
    config default
        command 'echo foo@something/bar'
    end
