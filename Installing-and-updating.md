# Installing/Updating

Initial installation and updates of packages happen by specifying
`--update`/`-u` or `--update-if-missing`/`-m` on the [command
line](Command-line).

In order to use a package, it has to exist in the local repository
(<code>[$FIG_HOME](Environment-variables)</code>).  If you start with a fresh
environment and simply run

    fig package/version:config -- echo foo

you're going to get a failure.  You need to tell Fig that it can do downloads

    fig --update-if-missing package/version:config -- echo foo

Once you've got the packages in your local repository, you don't have to use
one of the update options.

On the other hand, [retrieves](retrieve) won't happen without doing updates,
even if the package exists in the local repository.

In terms of observed environment, there is *no* difference between `--update`
and `--update-if-missing` unless someone used `--force` with `--publish`.
Without the `--force`, barring any file corruption, there will be no difference
between the local and remote repository versions of any downloaded package
versions.  With `--update`, unnecessary re-downloading of the same data for a
given package will happen (again assuming someone did not overwrite the remote
version of the package).

Note that `--update` **always** contacts the remote repository due to having to
look for forced publishes.  If you've used `--publish-local`, you will get a
failure when to trying to use your published package from another local working
directory; just use `--update-if-missing`/`-m` instead.

# Repository locking

In order to prevent local repository (`$FIG_HOME`) corruption, Fig will attempt
to lock the repository directory.  By default, Fig will wait for any existing
lock to be released.  By using the `--update-lock-response` option you can tell
Fig to fail if there's an existing lock or to ignore locking completely (which
may cause issues with other running instances of Fig).

Locking is currently not supported on MS Windows, i.e. `--update-lock-response`
is always forced to be "`ignore`".

Given the vagaries of NFS, if `$FIG_HOME` points to a directory on an NFS
mount, locking may or may not work.  You may not be able to get a lock at all
or you might think you're locking the directory when you really aren't.

# Unexpected file updates

If you run

    fig --update-if-missing …

and things get updated that you don't expect to be, especially if you see
messages starting with "Overwriting …", you may be the victim of truncated file
modification timestamps.

Some filesystems only preserve or copy file modification times to the
microsecond.  If Fig has to compare a modification timestamp on of those
filesystems to a timestamp on another filesystem that preserves modification
timestamps to the nanosecond, it will think that they are different and copy a
file when it does not need to.

You can force Fig to truncate modification times to the microsecond before
comparing by using `--microsecond-only-file-modification-time-comparisons`
command-line option or putting [`"only compare file modification times to the
microsecond":
true`](Configuration#only-compare-file-modification-times-to-the-microsecond)
into your configuration.

There is no need to use this option on macOS; it is always turned on on that
O/S.  This is due to APFS chopping nanoseconds off of modification times, even
on the same filesystem when using `cp -p …`.
