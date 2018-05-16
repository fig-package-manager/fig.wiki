# Expansion of "[package]" in retrieves

In order that files with the same name from different packages don't overwrite
each other, Fig does package name substitution in [retrieves](retrieve).  This
is done by substituting the string "[package]" with the name of the package
that is setting the variable.

For example, given packages A and B that are both defined as:

    resource classes.jar
    config default
        add CLASSPATH=classes.jar
    end

a straight-forward [base package](Base-package) defined as

    retrieve CLASSPATH->jars
    config default
        include A/1.2
        include B/3.4
    end

would have the `classes.jar` from one package overwrite the one from the other.
This is solved by package name substitution in the retrieve destination.  (The
conflict in the value of `CLASSPATH` can be taken care of by [variable
expansion](Variable-expansion).)  If our [base package](Base-package) is
defined as

    retrieve CLASSPATH->jars/[package]
    config default
        include A/1.2
        include B/3.4
    end

then the directory structure will look like this after copying:

    jars/A/classes.jar
    jars/B/classes.jar

Expansion can be prevented in the [v1 grammar](v1-grammar) or later by escaping
the left square bracket or by single quoting the value:

    retrieve VARIABLE->blah\[package]blah
    retrieve VARIABLE->'blah[package]blah'

See [variable expansion](Variable-expansion) for more.
