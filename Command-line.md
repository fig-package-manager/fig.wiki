# Command-line Usage

Running under Fig:

    fig [...] [DESCRIPTOR] [-- COMMAND]
    fig [...] [DESCRIPTOR] --command-extra-args VALUES
    fig [...] [DESCRIPTOR] --run-command-statement

Publishing packages:

    fig {--publish | --publish-local} [--force] DESCRIPTOR [...]

Local repository maintenance:

    fig --clean DESCRIPTOR [...]

Querying:

    fig {--list-local | --list-remote}                                      [...]
    fig {-g | --get} VARIABLE                                  [DESCRIPTOR] [...]
    fig --list-dependencies [...list options...]               [DESCRIPTOR] [...]
    fig --list-variables    [...list options...]               [DESCRIPTOR] [...]
    fig --list-configs                                         [DESCRIPTOR] [...]
    fig --source-package FILE                                  [DESCRIPTOR] [...]
    fig {-T | --dump-package-definition-text}                  [DESCRIPTOR] [...]
    fig --dump-package-definition-parsed                       [DESCRIPTOR] [...]
    fig --dump-package-definition-for-command-line             [DESCRIPTOR] [...]

List options (represented as "[...list options...]" above):

      [--list-tree | --json | --yaml | --graphviz]
      [--list-all-configs]

Standard options (represented as "`[...]`" above):

      [-u | --update | -m | --update-if-missing]
      --update-lock-response {wait | fail | ignore}

      [{-s | --set}            VARIABLE=VALUE]
      [{-p | --add | --append} VARIABLE=VALUE]

      [--resource       PATH]
      [--archive        PATH]
      [{-i | --include} DESCRIPTOR]
      [--include-file   PATH:CONFIG]
      [--override       DESCRIPTOR]

      [-R | --suppress-retrieves] [--suppress-cleanup-of-retrieves]
      [--suppress-all-includes] [--suppress-cross-package-includes]
      [--suppress-includes-beyond-package-depth COUNT]

      [--file PATH] [--no-file]
      [{-c | --config} CONFIG]

      [-l | --login]

      [--log-level LEVEL] [--log-config PATH | --log-to-stdout]
      [--figrc PATH]      [--no-figrc] [--no-remote-figrc]

      [--suppress-vcs-comments-in-published-packages]
      [--suppress-warning-include-statement-missing-version]
      [--suppress-warning-unused-retrieve]

Information:

    fig --help
    fig --help-long
    fig --options
    fig {-v | --version | --version-plain}

A `DESCRIPTOR` is a [package descriptor](Package-Descriptor).

Almost all operations involve a [base package](Base-package).  Where the [base
package](Base-package) comes from is determined by whether a
[descriptor](Package-Descriptor) is specified and whether a [publish
action](publishing) is invoked.

Pay attention to [quoting and escaping](Command-line-quoting); values on the
command-line are interpreted close to the way that the [v1 grammar](v1-grammar)
does.

# Options by type

## Fig information

    -?, -h, --help                   display short usage summary
        --help-long                  display full usage
        --options                    just list Fig options
    -v, --version                    print Fig version
        --version-plain              print Fig version without embellishment (no newline)

## [Repository information](querying)

        --list-local, --list         list packages in $FIG_HOME
        --list-remote                list packages in remote repository

## [Package information](querying)

    -g, --get VARIABLE               print value of environment variable VARIABLE
        --list-configs               list configurations
        --list-dependencies          list package dependencies, recursively
        --list-variables             list all variables defined/used by package and its dependencies
        --list-tree                  for listings, output a tree instead of a list
        --json                       for listings, output JSON (http://json.org)
        --yaml                       for listings, output YAML (http://yaml.org)
        --graphviz                   for listings, output DOT (http://graphviz.org/content/dot-language)
        --list-all-configs           for listings, follow all configurations of the base package
        --source-package FILE        print package FILE was retrieved from
    -T  --dump-package-definition-text
                                     emit the unparsed definition of the base package, if there is one
        --dump-package-definition-parsed
                                     emit the parsed definition of the base package
        --dump-package-definition-for-command-line
                                     emit the synthetic package for the other options (--set/--archive/etc.)

## [Package/configuration specification](Package-definition)

    -c, --config CONFIG              apply configuration CONFIG, default is "default"
        --file FILE                  read package definition FILE. Use '-' for stdin. See also --no-file
        --no-file                    ignore package.fig/application.fig file in current directory
        --suppress-all-includes      don't process include statements
        --suppress-cross-package-includes
                                     don't process includes of configs from other packages
        --suppress-includes-beyond-package-depth DEPTH
                                     only process includes to the package depth specified (you want 2 or greater)

The following are equivalent to the statements by the same name in a [package
definition file](Package-definition-file): <code>[add](add)</code>,
<code>[append](append)</code>, <code>[set](set)</code>,
<code>[include](include)</code>, <code>[include-file](include-file)</code>,
<code>[override](override)</code>, <code>[archive](archive)</code>, and
<code>[resource](resource)</code>.  See also [package
definition](Package-definition).

    -p, --append VARIABLE=VALUE      append (actually, prepend) VALUE to PATH-like environment variable VARIABLE
        --add VARIABLE=VALUE         prepend VALUE to PATH-like environment variable VARIABLE (synonym for --append)
    -s, --set VARIABLE=VALUE         set environment variable VARIABLE to VALUE
    -i, --include DESCRIPTOR         include package/version:config specified in DESCRIPTOR in environment
        --include-file PATH:CONFIG   include package-definition-in-file:config in environment (incompatible with --publish)
        --override DESCRIPTOR        dictate version of package as specified in DESCRIPTOR
        --archive PATH               include PATH archive in package (when using --publish)
        --resource PATH              include PATH resource in package (when using --publish)

Note that the order of these options statements is significant in the same way
that they would be if their statement equivalents were to go into a
<code>[config](config)</code> block in a [package definition
file](Package-definition-file).  Thus, running

    fig --set FOO=BAR --include package/version:config ...

is significantly different than running

    fig --include package/version:config --set FOO=BAR ...

Also, pay attention to [quoting and escaping rules](Command-line-quoting).

## [Publishing](publishing)

        --publish                    install package in $FIG_HOME and in remote repo
        --publish-local              install package only in $FIG_HOME
        --publish-comment COMMENT    comment to include in published package
        --publish-comment-file PATH  file to include as a comment in published package
        --force                      force-overwrite existing version of a package to the remote repo
        --suppress-vcs-comments-in-published-packages
                                     don't attempt to identify version control information when publishing

## [Running commands](Runtime-use)

        --run-command-statement      run the command in package definition file (i.e. with no package descriptor specified)
        --                           end of Fig options; anything after this is used as a command to run
        --command-extra-args         end of Fig options; anything after this is appended to the end of a
                                     "command" statement in a "config" block.

Note that the values after `--` and `--command-extra-args` are subject to
[quoting and escaping](Command-line-quoting).

*Warning*: if the [package definition](Package-definition) uses the [v1
grammar](v1-grammar) or later, then the use of `--command-extra-args` will
force the <code>[command](command)</code> statement to not use the shell, even
if the <code>[command](command)</code> statement has only one component.

## [Repository maintenance](Installing-and-updating)

    -u, --update                     check remote repo for updates, download to $FIG_HOME and process retrieves
    -m, --update-if-missing          check remote repo for updates only if package missing from $FIG_HOME
    -l, --login                      login to FTP repo as a non-anonymous user
    -R, --suppress-retrieves         don't process retrieves, even if they would otherwise be active
        --suppress-cleanup-of-retrieves
                                     don't delete files from unreferenced retrieves
        --clean                      remove package from $FIG_HOME
        --update-lock-response TYPE  what to do when update lock already exists
                                       (wait, fail, ignore, default is wait)
        --microsecond-only-file-modification-time-comparisons
                                     to deal with situations with truncated times; always on on macOS

## Output

        --log-config PATH            use PATH file as configuration for Log4r
        --log-to-stdout              write log output to stdout instead of stderr
        --log-level LEVEL            set logging level to LEVEL
                                       (off, fatal, error, warn, info, debug, all)
        --suppress-warning-include-statement-missing-version
                                     don't complain about an include statement without a version
        --suppress-warning-unused-retrieve
                                     don't complain about a retrieve statement that isn't used

## [Fig Configuration](Configuration)

        --figrc PATH                 add PATH to configuration used for Fig
        --no-figrc                   ignore ~/.figrc
        --no-remote-figrc            ignore $FIG_REMOTE_URL/_meta/figrc

# Options affected by [environment variables](Environment-variables)

## `--list-remote`

When using the `--list-remote` command against an FTP server, Fig uses a pool
of FTP sessions to improve performance. By default it opens 16 connections, but
that number can be overridden by setting the `FIG_FTP_THREADS` environment
variable.

## `--login`

By default, FTP URLs are accessed anonymously.  If you need to
[authenticate](Remote-authentication), use this option.
