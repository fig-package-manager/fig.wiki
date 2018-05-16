# Package definition file

The [definition of a package](Package-definition) for Fig can be done using a
file (by default "package.fig" or "application.fig") with a [simple
language](statements).  Comments consist of an octothorpe ("`#`") through end
of line.

At the top level of a file, you can put a <code>[grammar](grammar)</code>
statement, [asset](Asset-statements) or <code>[retrieve](retrieve)</code>
statements and <code>[config](config)</code> blocks.  At this level, order of
statements is not significant, with the exception of the
<code>[grammar](grammar)</code> statement which, if present, must be the first
one.

You need to have at least one <code>[config](config)</code> block for the
package to be useable.  The simplest file that could be referenced by anything
else would look like

    config default
    end

A <code>[config](config)</code> block can contain [environment
variable](Environment-variable-statements), <code>[include](include)</code>,
<code>[override](override)</code>, and <code>[command](command)</code>
statements.  Order of statements within <code>[config](config)</code> blocks is
significant, with the exception of <code>[override](override)</code> and
<code>[command](command)</code> statements, which can appear anywhere in a
block, in any order.

A simple (nonsensical) example definition file that contains one of each kind
of statement:

    grammar v1

    archive path/somefile.tar.gz
    resource foo/*.jar

    retrieve LOCATION_VARIABLE->"some relative directory path/[package]"

    config default
        set VARIABLE=value
        add CLASSPATH='foo.jar'

        include dependency/1.2.3
        override indirect-dependency/4.5.6

        command
            echo 'Hello,' "world!"
        end
    end

Note that Fig doesn't care about newlines (other than for comments), just
whitespace.  You could take the above file and replace the newlines with space
characters and Fig would treat it just the same.

For more details see the [v0](v0-grammar), [v1](v1-grammar), and
[v2](v2-grammar) grammars, and individual statement descriptions.

# Package contents

You tell Fig what to include in your package using [asset
statements](Asset-statements) (<code>[resource](resource)</code> and
<code>[archive](archive)</code>).  The primary difference between the two is
that the contents of the files referenced by <code>[archive](archive)</code>
statements are extracted upon installation.  Thus, given a `package.fig` or
`application.fig` file containing the statements

    archive  path/somefile.tar.gz
    resource foo/*.jar

the bundled up package will contain all of the jar files in the `foo/`
subdirectory of the current directory and the `somefile.tar.gz` archive.  When
package is installed, the jar files will be in a `foo` subdirectory of the
package directory and the `somefile.tar.gz` contents will be extracted.

If multiple archives contain the same file, one version will end up overwriting
the other.  There are no guarantees as to which version of a file will be the
last one written.

## Caveat

In the current repository format, archives in a package are stored in a single
flat directory.  This means that if the last component of the path for an
<code>[archive](archive)</code> statement or a URL for a
<code>[resource](resource)</code> statement are not unique, you will run into
problems.  In a definition file containing:

    archive  a-path/somefile.tar.gz
    archive  another-path/somefile.tar.gz
    archive  http://example/some/path/somefile.tar.gz
    resource ftp://whatever/foo/bar/somefile.tar.gz

all of the files would end up clobbering each other.  Fig does check for this
situation and will prevent publishing such a package, but it's something you
need to look out for.  Note that same-named local resources with different
paths are fine:

    resource something/somefile.tgz
    resource wherever/somefile.tgz

# Declaring dependencies

You declare dependencies using <code>[include](include)</code> and
<code>[include-file](include-file)</code> statements.  You use
<code>[override](override)</code> statements to affect your dependencies'
dependencies.

# Specifying runtime environment

You declare the environment via [environment
variable](environment-variable-statements) and
<code>[retrieve](retrieve)</code> statements.

# Default commands

If a command to run is not given on the `fig` [command-line](Command-line), the
command in a <code>[command](command)</code> statement is executed.

# Where to put the contents of a depended upon package

If you need to get the contents of a package to a location outside of the
repository, you use a <code>[retrieve](retrieve)</code> statement.
