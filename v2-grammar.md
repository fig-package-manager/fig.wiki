# The v2 grammar

This is identical to the [v1 grammar](v1-grammar) with the addition of the
<code>[include-file](include-file)</code> statement.

# Triggering

To declare that a particular [package definition file](Package-definition-file)
should be parsed in this format, use a <code>[grammar](grammar)</code>
statement:

    grammar v2

Note that, if there is no <code>[grammar](grammar)</code> statement in a file,
then the [v0 grammar](v0-grammar) will be used.

# Simplified representation

A quick summary of the v2 grammar (see the details for each statement for full
syntax):

    # Shell/Awk/Perl/Ruby/etc.-like comments
    #
    # Newlines are not treated differently from any other whitespace other than
    # for terminating comments.  For a file that contains no comments, all
    # newlines could be substituted with space characters and Fig will parse it
    # identically.

    # Order of statements at the file level is NOT significant, except for the
    # grammar statement, which has to be the first statement in a file and
    # cannot appear anywhere other than as the first statement.

    # If the grammar statement is not present, then the v0 grammar is assumed.
    grammar v2

    resource [path | URL]
    archive  [path | URL]

    retrieve VARIABLE->relative/path/to/directory

    config name
        # Order of statements within a config IS significant (except for
        # overrides and the command statement).
        set VARIABLE=value
        add VARIABLE=value
        override package/version
        include package/version:config
        include-file path:config

        command
            echo "some command" 'to run'
        end
    end

The `package/version:config` in the <code>[include](include)</code> and
`package/version` in the <code>[override](override)</code> above are [package
descriptors](Package-Descriptor).

# Comments

Comments start with an octothorpe ("#") and end at the next newline.
Octothorpes can be included in a value by [quoting](v1-grammar-quoting) them.

    grammar v2
    resource "foo#bar"

    config default
        set foo='bar#baz'
    end
