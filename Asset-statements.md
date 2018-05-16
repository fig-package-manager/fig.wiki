# Asset statements

These are used to specify what files go into a package.

* <code>[archive](archive)</code>
* <code>[resource](resource)</code>

# **WARNING**

All local paths are treated as relative to the current directory, even if you
think it's absolute, i.e., on a \*nix-like system,

    archive /usr/share/dict/words.gz

will be treated as `$PWD/usr/share/dict/words.gz`.

# Syntax

The syntax in a [package definition file](Package-definition-file) is

    archive  URL
    archive  local/path
    resource URL
    resource local/path

On the [command-line](Command-line), the syntax is

    fig --archive  URL ...
    fig --archive  local/path ...
    fig --resource URL ...
    fig --resource local/path ...

The location cannot be empty.

For the command-line, note [command-line quoting](Command-line-quoting).

For package definition files, in the [v0 grammar](v0-grammar), no whitespace,
at signs, semicolons, colons, quotes (single or double), less-than signs,
greater-than signs, or pipe symbols are allowed in the value (In terms of a
regular expression, the allowed values are `[^@'"<>|\s]+`).  If the value
contains glob characters (`*?[]{}`), it's a syntax error for the value to be in
double quotes.  If the value does not contain glob characters, it may be
surrounded by double quotes (but still cannot contain whitespace).  There is no
way to prevent globbing.

In the [v1 grammar](v1-grammar) and later, there are no special value
restrictions.  The value follows standard [quoting and
escaping](v1-grammar-quoting) rules; for escaping, there are no special
metacharacters.  To prevent globbing, put the value in single quotes.

# What happens with the value of the statement.

1. A determination is made of whether the value is a URL or not.  This is done
   by checking whether it matches the scheme part of [RFC
   1738](https://www.rfc-editor.org/rfc/rfc1738.txt).  I.e. it starts with a
   sequence of alphanumerics, plus signs, periods and hyphens, followed by a
   colon; as a regular expression this is `/ \A [a-z0-9+.-]+ : /ix`.
1. If the value is a URL, it will be downloaded from that path as part of
   [publishing](publishing) and will end up in the base directory.  Currently
   supported protocols are `ftp:`, `http:`, `https:`, `sftp:`, and `file:`.
   Behavior of URLs that contain query parameters or involve redirects is not
   well tested.
1. If the value is not a URL and not single-quoted, file globbing will be
   performed on it, allowing you to do things like include all jar files below
   a directory, e.g. "`resource jars/**/*.jar`".
   * If this is an <code>[archive](archive)</code> statement, then the file
     will be copied at [publish](publishing) time and, at time of
     [update](Installing-and-updating), it will be extracted.
   * If this is a <code>[resource](resource)</code> statement, then the file
     will be copied at [publish](publishing) time.  The relative path will be
     preserved.
