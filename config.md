# `config`

A grouping of statements that specifies dependencies, runtime environment, and
default commands.  For all packages, there needs to be a configuration named
"default" or you will always have to specify a configuration on the
command-line or in an <code>[include](include)</code> statement when referring
to the package.

Statement order within a `config` block is significant (with the exception of
[overrides](override) and the <code>[command](command)</code> statement), e.g.
the order that a series of <code>[add](add)</code> statements is in will
determine the order that the directories end up in in a PATH-like variable.

Contained statement types: [environment
variable](environment-variable-statements), <code>[command](command)</code>,
<code>[include](include)</code>, <code>[include-file](include-file)</code>, and
<code>[override](override)</code>.  Only one <code>[command](command)</code> is
allowed.

# Syntax

In a [package definition file](Package-definition-file):

    config name
        override …
        set …
        add …
        include …
        include-file …    # With the v2 grammar.
        command …
    end

The name of a `config` block may only consist of alphanumerics, underscore,
hyphen, and period, as described in [package descriptor](Package-Descriptor),
and cannot be [quoted or escaped](v1-grammar-quoting).

Blocks may not be nested.  If you wish to incorporate the effects of one
configuration into another, use an <code>[include](include)</code> statement.

There is no difference in syntax between the [v0](v0-grammar) and
[v1](v1-grammar) grammars.  The [v2 grammar](v2-grammar) allows
<code>[include-file](include-file)</code> statements.

There is no representation of this statement type on the
[command-line](Command-line), but all values specified by
`--set`/`--add`/`--include`/`--include-file`/`--override` options are put into
an in-memory default configuration.
