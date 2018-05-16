# Examples

Fig lets you configure environments three different ways:

* From the command line
* From a [package definition file](Package-definition-file) either named
  "package.fig" or "application.fig" in the current directory or specified via
  the `--file` option
* From packages included indirectly via one of the previous two methods

# Command Line

To get started, let's define an environment variable via the command line and
execute a command in the new environment. We'll set the "GREETING" variable to
"Hello", then run a command that uses that variable:

    $ fig -s GREETING=Hello -- 'echo $GREETING, World'
    Hello, World

Also note that when running Fig, the original environment isn't affected:

     $ echo $GREETING
     <nothing>

Fig also lets you append environment variables using the system-specified path
separator (e.g. colon on Unix, semicolon on windows). This is useful for adding
directories to the CLASSPATH, PATH, LD_LIBRARY_PATH, etc. For example, let's
create a "bin" directory, add a shell script to it, then include it in the
PATH:

    $ mkdir bin
    $ echo 'echo $GREETING, World' > bin/hello
    $ chmod +x bin/hello
    $ fig -s GREETING=Hello -p PATH=bin -- hello
    Hello, World

How could you use Fig in the real world?  Let's suppose a package.fig exists in
the current directory and a "build" config section references one or more Java
packages that populate CLASSPATH, and/or whose dependencies also contribute to
CLASSPATH via "append" statements.  Then a typical invocation of fig to run a
Java compile might look something like this:

    $ fig --update-if-missing --config=build  -- 'javac -cp $CLASSPATH:/more/paths -d classes src/main/java/com/my.org/Main.java more/files.java'

Fig packages included in the "config" section\--and their transitive
dependencies\--are retrieved from the Fig repo if not already existing locally
in $FIG_HOME.  Fig aggregates into the CLASSPATH environment variable a
delimiter-separated list of paths to each of those packages in the dependency
tree, and then calls *javac* in the context of that CLASSPATH.

# Fig Files

You can also specify environment modifiers in files. Fig looks for a
[file](Package-definition-file) called "package.fig" or "application.fig" in
the current directory and automatically processes it.

This "package.fig" file implements the previous example:

    config default
        set GREETING=Hello
        append PATH=@/bin
    end

Then we can just run:

    $ fig -- hello
    Hello, World

NOTE: The '@' symbol in a given package.fig file (or in a published
dependency's .fig file) represents the full path to that file's directory.  The
above example would still work if we just used "bin", but later on when we
publish our project to the shared repository we'll definitely need the '@',
since the project directories will live in the Fig-home rather than under our
current directory).

A single Fig file may have multiple configurations:

    config default
        set GREETING=Hello
        append PATH=@/bin
    end

    config french
        set GREETING=Bonjour
        append PATH=@/bin
    end

# Config Sections

Configurations other than "default" can be specified using the "-c" option:

    $ fig -c french -- hello
    Bonjour, World

The statements from one config section can be incorporated into another config
section via an `include` statement:

    config default
        include :spanish
    end

    config spanish
        set GREETING="Buenas Dias"
        append PATH=@/bin
    end

Note that config statements cannot be nested within a Fig file.  I.e. the
following is _invalid_:

    config foo
        config bar
        end
    end

# Packages

Let's share our little script with the rest of the team by bundling it into a
package and publishing it. First, point the `FIG_REMOTE_URL` [environment
variable](Environment-variables) to the remote repository. If you just want to
play around with Fig, you can have it point to a local directory:

    $ export FIG_REMOTE_URL=file://$(pwd)/remote

Before we publish our package, we'll need to tell Fig which files we want to
include. We do this by using the <code>[resource](resource)</code> statement in
our "package.fig" file:

    resource bin/hello

    config default...

Now we can share the package with the rest of the team by using the `--publish`
option:

    $ fig --publish hello/1.0.0

Once the package has been published, we can include it in other environments
with the `-i` or `--include` option.  (For the purpose of this example, let's
first move the "package.fig" file out of the way, so that it doesn't confuse
Fig or us.) The "hello/1.0.0" string represents the name of the package and the
version number.

    $ mv -vi package.fig package.bak
    $ fig -u -i hello/1.0.0 -- hello
    ...downloading files...
    Hello, World

The `-u` (or `--update`) option tells Fig to check the remote repository for
packages if they aren't already installed locally (Fig will never make any
network connections unless this option is specified). Once the packages are
downloaded, we can run the same command without the `-u` option:

    $ fig -i hello/1.0.0 -- hello
    Hello, World

When including a package, you can specify a particular configuration by
appending it to the package name using a colon:

    $ fig -i hello/1.0.0:french -- hello
    Bonjour, World

# Retrieves

By default, the resources associated with a package live in the Fig home
directory, which defaults to "$HOME/.fighome". This doesn't always play nicely
with IDE's however, so Fig provides a "retrieve" statement to copy resources
from the repository to the current directory.

For example, let's create a package that contains a library for the "foo"
programming language. Define a "package.fig" file:

    resource lib/hello.foo
    config default
        append CLASSPATH=@/lib/hello.foo
    end

Then:

    $ mkdir lib
    $ echo "print 'hello'" > lib/hello.foo
    $ fig --publish hello-lib/3.2.1

Create a new "application.fig" file (first moving to a different directory or
deleting the "package.fig" we just used for publishing):

    retrieve CLASSPATH->lib/[package]
    config default
        include hello-lib/3.2.1
    end

Upon a `fig --update`, each resource in CLASSPATH will be copied into
lib/[package], where [package] resolves to the resource's package name (minus
the version).

     $ fig -u
     ...downloading...
     ...retrieving...
     $ cat lib/hello-lib/hello.foo
     print 'hello'

# Examples of packaging open source projects

* A C program/library, [curl](Example-curl).
* A Java library, [Clojure](Example-Clojure).
