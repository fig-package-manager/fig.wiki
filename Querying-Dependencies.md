# Querying Dependencies

# `--list-dependencies`

This will give you the total set of packages you're pulling in.

For example, if you have package A which depends upon packages B and C which
both depend upon package D, running

    fig --list-dependencies A/1.2.3

will give you

    B/2.3.4
    C/3.4.5
    D/4.5.6

If there are no dependencies and stdout is connected to a terminal you'll get:

    fig --list-dependencies package-with-no-dependencies/1.2.3

    <no dependencies>

However, if stdout is not connected to a terminal:

    fig --list-dependencies package-with-no-dependencies/1.2.3 | cat

    [no output]

# Tracing where dependencies come from

If you want to figure out where dependencies are coming from or all possible
dependencies, you can add
<code>[--list-tree/--list-all-configs/--yaml/--json/--graphviz](Querying-Deeper)</code>
to `--list-dependencies`.
