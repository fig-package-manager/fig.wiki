# Creating a tarball out of Fig packages.

Getting files out of Fig so that they can be used elsewhere requires some abuse
of Fig.  Fig was designed to have your code run under it, with the filesystem
managed in a way that you don't care about and your programs locating things by
environment variables.

# Requirements for your dependencies

You can't depend upon arbitrary package and get its contents as if it were a
tarball.  Anything that you want from the package must be directly referenced
from an environment variable or be in a subdirectory that is referenced by an
environment variable.

Given a package defined as

    resource documentation/vitally-important-instructions.txt
    config default
    end

there is no way for you depend upon the package and to get at
`vitally-important-instructions.txt`.  You have to have the package give you a
handle on the things that you want, e.g.

    resource documentation/vitally-important-instructions.txt
    config default
        set DIRECTIONS=@/documentation/vitally-important-instructions.txt
    end

This has to be the case all the way up the dependency chain; your dependencies'
dependencies' dependencies need to give you these hooks.

You can use <code>[--list-dependencies](Querying-Dependencies)</code> to find
everything you depend upon.

# Requirements for your base package

In your [base package](Base-package), you need to one, declare your
dependencies, and two, tell Fig where to put files.

There's nothing unusual about the former; you just use
<code>[include](include)</code> statements.

    config default
        include dependency-one/whatever-version
        include dependency-two/whatever-version:someconfig
        include dependency-three/whatever-version
    end

Specifying where to put files requires a bit of planning.  You also need to
understand how [retrieve](Retrieve-expansion) and
[variable](Variable-expansion) expansions work.

Since you're going to be doing everything else outside of Fig, you don't need
to use any features other than <code>[include](include)</code> and
<code>[retrieve](retrieve)</code> statements.  (Well, you'll need a "default"
<code>[config](config)</code> block to put the includes in.)

## When life is peaches and cream

In a simple world where you know there are no conflicting file names, you can
just give a flat layout in your <code>[retrieve](retrieve)</code> statements.
One common case is for systems that consist of scripts for Java programs that
should be in the `PATH` with jar files that should be in `CLASSPATH`.

    retrieve PATH->bin
    retrieve CLASSPATH->lib/jars
    config default
        include ...
        include ...
        ...
    end

There's nothing preventing you from putting multiple things into the same
directory.  Say one of your dependencies has separate `SCRIPTS` and `BINARIES`
variables:

    retrieve SCRIPTS->bin
    retrieve BINARIES->bin
    config default
        include ...
        include ...
        ...
    end

## Things get complicated

When you've got dependencies that can have files containing the same names, you
need to figure out how you're going to break out your directory structure.
(You need to understand [retrieve expansion](Retrieve-expansion) in order to
understand the "`[package]`" usage in the examples below.)

### Isolated packages

One scheme is to put the entire contents of packages into their own
directories, then, if necessary, put symlinks into your directories that point
to the correct file within a package.

    bin/
    jars/
    lib/
    packages/
        dependency-a/
            bin/
            jars/
            lib/
        dependency-b/
            bin/
            jars/
            lib/
        ...

To get this to happen, define your [base package](Base-package) something like
this:

    retrieve PATH->packages/[package]/bin
    retrieve CLASSPATH->packages/[package]/jars
    retrieve LD_LIBRARY_PATH->packages/[package]/lib
    config default
        include ...
        include ...
        ...
    end

### Minimal segregation

An alternative is to keep a single base directory structure and break things
out under those.  Say you want a file layout like

    bin/
    jars/
        dependency-a/
        dependency-b/
        ...
    lib
        dependency-a/
        dependency-b/
        ...

You can get this sort of thing with a [base package](Base-package) that looks
like:

    retrieve PATH->bin
    retrieve CLASSPATH->jars/[package]
    retrieve LD_LIBRARY_PATH->lib/[package]
    config default
        include ...
        include ...
        ...
    end

# Building the tarball

Assuming you're creating tarballs with versioned contents (the tarball contains
a single base directory with everything else within that), you've got to deal
with the issue that Fig only works based upon the current directory.

    mkdir my-system-v1.2.3

    # ... whatever you need to do to put your stuff in the directory ...

    # Use parentheses to create a subshell with its own current directory:
    (cd my-system-v1.2.3 && fig --update --file path/to/application.fig)
    tar zcf my-system-v1.2.3.tar.gz my-system-v1.2.3

# Requirements for your run time

Since you're stepping outside the bounds of Fig's runtime, you need to take
care of the environment yourself.  You had to specify variables for your
<code>[retrieve](retrieve)</code> statements, so you've got a good start on
identifying what you need to set up.  One thing to watch out for is variables
using [sub-path preservation](Variable-expansion), i.e. they've put "`//`" into
their values.  For example, if one of your dependencies does something like

    # This will do a recursive search for jar files.
    resource jars/**/*.jar
    config default
        add CLASSPATH=@/jars/one.jar
        add CLASSPATH=@/jars/two.jar
        add CLASSPATH=@/jars//subsystem-a/bing.jar
        add CLASSPATH=@/jars//subsystem-a/bang.jar
        add CLASSPATH=@/jars//subsystem-a/bong.jar
        add CLASSPATH=@/jars//subsystem-b/alpha.jar
        add CLASSPATH=@/jars//subsystem-b/beta.jar
    end

then you're not going to have a single directory containing all the jar files
from that package.

Unfortunately, your <code>[retrieve](retrieve)</code> statements may not cover
all the variables you need; a package may define any number of environment
variables not related to files.  You need to ensure that those are set up at
run time.  To make sure that you've covered everything, you probably want to
use <code>[--list-variables](Querying-Variables)</code> (potentially with the
<code>[--list-tree](Querying-Deeper)</code> option as well).

    fig --list-variables --list-tree
