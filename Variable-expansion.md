# Expansions in environment variables

The values of <code>[set](set)</code> statements and the components of [path
statements](Path-statements) are subject to expansion of at signs (`@`) and
based upon <code>[retrieve](retrieve)</code> statements.

Fig works under the assumption that any variable could represent a filesystem
path, so these expansions are applied to any variable manipulated within Fig.
Environment variables inherited by Fig are not subject to this.

# When expansion will occur

Variable expansion only happens in [named packages](Named-vs-unnamed-packages).
Furthermore, since <code>[retrieve](retrieve)</code> statements are only
effective if `--update` or `--update-if-missing` are specified on the
[command-line](Command-line), you can get different values for variables based
upon whether you're updating or not.  (Theoretically, this should not affect
the behavior of programs that correctly use the effects of [environment
variables](Environment-variable-statements).)

# Preventing expansion

As the author of a package, you can prevent at sign expansion by escaping the
at sign (see below).  There is no way to prevent the
<code>[retrieve](retrieve)</code> statements in a package using your package
from taking effect.

# At signs

First, all at signs (`@`) are replaced with the base directory of the package,
unless escaped.  E.g., for a [named package](Named-vs-unnamed-packages)
containing

    config default
        set VARIABLE=FOO@BAR
    end

the value of `VARIABLE` will have `@` replaced with a subdirectory of
<code>[$FIG_HOME](Environment-variables)</code>.  You can prevent the expansion
from happening (if, say, you need an at sign as part of the value) by escaping
with a backslash or using [v1 grammar quoting](v1-grammar-quoting).  For
example, the value of `VARIABLE` given

    config default
        set VARIABLE=FOO\@BAR
    end

or

    grammar v1
    config default
        set VARIABLE='FOO@BAR'
    end

will be "FOO@BAR".

# Retrieves

After at sign substitution, [retrieves](retrieve) are taken account.  Since a
`retrieve` will change the path for a given file or directory, the variable
needs to have the new location substituted.

By default, files will copied directly into the target directory, truncating
any sub-paths.  Say that `@/foo/bar/baz/somefile` is the location of a file
within a package and that the following statements are in effect (they *will*
be in separate packages):

    retrieve SOMEPATH->somedirectory
    set      SOMEPATH=@/foo/bar/baz/somefile

Then, `somefile` will be copied into `somedirectory` and `SOMEPATH` will be set
to "somedirectory/somefile".  If you need to preserve subdirectory structure,
indicate this in the value by using `//` as a directory delimiter at the level
that you need preserved.  If these statements are in effect:

    retrieve SOMEPATH->somedirectory
    set      SOMEPATH=@/foo/bar//baz/somefile

Then, `somefile` will be copied into `somedirectory/baz` and `SOMEPATH` will be
set to "somedirectory/baz/somefile".

Note also that the right hand side of the <code>[retrieve](retrieve)</code>
statement is subject to [retrieve expansion](Retrieve-expansion).  If we've got
a [base package](Base-package) like

    retrieve SOMEPATH->somedirectory/[package]
    config default
        include croutons/57
        include cranberries/29
    end

then files referenced by variable statements that manipulate `SOMEPATH` in
package "croutons" will be copied under `somedirectory/croutons` and likewise
`SOMEPATH` files from the package "cranberries" will end up under
`somedirectory/cranberries`.

## Directories vs. files

The value of a retrieve is _always_ treated as a directory (you cannot retrieve
to a file name) that is a subdirectory of the current directory, even if it has
a leading slash.  There is no way to retrieve to an absolute path.

If the value of a variable points to a file, then the file will end up in the
retrieve directory.

If the value of a variable points to a directory, then the directory's contents
will end up in the retrieve directory; the variable directory itself does not
have a representation in the retrieve directory.

Given statements

    retrieve SOMEPATH->somedirectory
    set      SOMEPATH=@/wherever/example.txt

the file will end up in "`somedirectory/example.txt`".

Given a "wherever" directory containing

    alpha.ext
    subdirectory/beta.otherext

and statements

    retrieve SOMEPATH->somedirectory
    set      SOMEPATH=@/wherever

the retrieve will create paths "`somedirectory/alpha.ext`" and
"`somedirectory/subdirectory/beta.otherext`".
