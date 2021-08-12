# Environment Variables that affect Fig

These are the environment variables that affect Fig.  See [environment variable
statements](Environment-variable-statements) for environment variables that
affect your stuff.

You must either set `FIG_REMOTE_URL` or have a value for "default
FIG_REMOTE_URL" in your local [configuration](configuration).  All other
variables are optional.


# Package storage

## `FIG_REMOTE_URL`

URL for the remote repository.

## `FIG_HOME`

Path of local repository cache. Defaults to `$HOME/.fighome`.


# File transfer

## `FIG_USERNAME` and `FIG_PASSWORD`

Can be used for [authentication with FTP with `--login` or with
SFTP](Remote-authentication).

## `FIG_FTP_THREADS`

Optional - Size of FTP session pool. Defaults to 16.


# Running programs

## `SHELL` and `ComSpec`

When [running an external program](Runtime-use), Fig uses the value of
`ComSpec` on Windows and `SHELL` elsewhere.

## `FIG_SVN_EXECUTABLE` and `FIG_GIT_EXECUTABLE`

When publishing, Fig attempts to discover information from Subversion and Git.
By default, it will try to run "svn" and "git", meaning that those programs
will need to be in your `PATH`, but you can set these variables to alternate
locations or to the empty string to turn off support for that specific VCS.


# Fig's Ruby runtime

## `FIG_EXPORT_VARIABLE_*`

There are various variables that affect the Ruby runtime that is executing
`fig` that the user may need to use for their own purposes.  In order to allow
for that, environment variables that start with `FIG_EXPORT_VARIABLE_` will be
exported to child processes and exposed to options like `--get` without that
prefix.

For example, assuming no package is manipulating `FOO`, running

    FOO=base FIG_EXPORT_VARIABLE_FOO=overridden fig --get FOO

will emit `overridden`.

Again, the reason this exists is to allow for setting up the Fig runtime
environment while preserving values that the user may care about, e.g.

```bash
for variable in GEM_HOME GEM_PATH GEM_SKIP LD_LIBRARY_PATH RUBYLIB RUBYLIB_PREFIX RUBYOPT RUBYPATH RUBYSHELL
do
    eval variable_value="\"\$$variable\""

    if [[ -n $variable_value ]]
    then
        eval export "FIG_EXPORT_VARIABLE_$variable=\"$variable_value\""
        unset $variable
    fi
done

export GEM_PATH=/some/fig/installation/path
```
