# Quoting and escaping on the command-line

Fig endeavors to make quoting and escaping simple, consistent, and follow the
[Principle of Least
Surprise](https://en.wikipedia.org/wiki/Principle_of_least_astonishment).
Unfortunately, on the command-line, being consistent and following the
Principle of Least Surprise results in conflicts.

Command-line quoting and escaping is defined in terms of the [v1
grammar](v1-grammar), with parsing described in ways that it differs from that.


# Commands

For [runtime use](Runtime-use), the only metacharacters are backslash and the
"@" sign (due to [command-line expansion](Command-line-expansion)); everything
else is passed through to the shell or program.  For example

    fig -- echo '"foo"'

will emit «`"foo"`» because the shell will not be involved and

    fig -- 'echo "foo"'

will emit «`foo`» because the shell will be involved.  Attempting to run

    fig -- echo '\"foo\"'

or

    fig --command-extra-args "\'foo\'"

will result in a syntax error because quotes are not metacharacters in this
context.


# `--archive`/`--resource`

Asset option values are treated like their [equivalent
statements](asset-statements), but as if whitespace was allowed in the middle
of a bare value. Thus,

    fig --set variable=value --resource '"somepath/*"'

is treated as if it were double quoted and the quotes won't end up in the
value.

If globbing is not desired, the values need to be surrounded by single quotes,
e.g.

    fig --set variable=value --resource "'somepath/*'"



# `--set`/`--add`/`--append`

The values are parsed identically to the syntax of their [equivalent
statements](Environment-variable-statements) with the exception that an
unquoted right-hand side of the equals sign is treated as if whitespace was
allowed in the middle of a bare value.

Thus, running

    fig --set 'foo=bar baz'

or

    fig --set 'foo="bar baz"'

is net equivalent to a file containing

    set foo="bar baz"

Thus, also, running

    fig --set "foo=bar\'baz"

is the equivalent of a file containing

    set foo=bar\'baz

This causes similar syntax errors, e.g.

    fig --set "foo=\"bar\'baz\""

is a syntax error because

    set foo="bar\'baz"

is a syntax error (no escaping of single quotes inside double quotes).
