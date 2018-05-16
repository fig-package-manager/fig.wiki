# Remote authentication

When accessing remote files, Fig needs authentication information for SFTP and
will attempt to use it for FTP if the `--login` option is specified.  If
authentication information cannot be found for a given SFTP URL, Fig will exit
with an error.  If authentication information cannot be acquired for a given
FTP URL, anonymous FTP will be attempted.

Where authentication information is looked for is based upon whether the file
is part of the remote repository (e.g. a [package
definition](Package-definition) or [the version of figrc in the
repository](configuration)) or is an [asset](Asset-statements).

For assets, Fig will look in [`~/.netrc`](http://man.he.net/man5/netrc).

For repository files, Fig will first consult the `FIG_USERNAME` and
`FIG_PASSWORD` environment variables.  If those are not set, Fig will attempt
to match the host in [`~/.netrc`](http://man.he.net/man5/netrc).  Failing that,
the user will be prompted for the username/password.
