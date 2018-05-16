# Quoting and escaping in a v1 package definition file

Most values in a [v1](v1-grammar) or later [package definition
file](Package-definition-file) can appear as unquoted, double quoted, and
single quoted in ways similar to most Unix shells.  For example, a simple
resource can appear as any one of

    resource a-file.txt
    resource "a-file.txt"
    resource 'a-file.txt'

Similarly, an environment variable can be specified as any of

    set foo=bar
    set foo="bar"
    set foo='bar'

Unquoted and double quoted values act identically except that double quoted
values allow whitespace and don't consider a single quote to be a
metacharacter.  Single quoting a value disables most metacharacters and
side-effects.

Escaping of metacharacters is done via backslashes ("\").  Escaping of a
character that is not a metacharacter is a syntax error.  Due to the variety of
[expansions](expansions), what the set of metacharacters is varies depends upon
context; in general, at least backslash and one or both of single quote and
double quote are considered metacharacters.

For unquoted values, both single and double quote are considered
metacharacters.  Context-specific metacharacters are in effect.

For double quoted values, single quotes are *not* metacharacters and it is a
syntax error to escape one.  Context-specific metacharacters are in effect.

For single quoted values, *only* single quotes and backslash are
metacharacters, regardless of context.

# Interaction with comments

There is no way to get an octothorpe in a value without quoting.  The code

    set foo=bar#baz

will set the `foo` variable to "bar".  It is necessary to use one of

    set foo='bar#baz'
    set foo="bar#baz"

to set the value of `foo` to "bar#baz".

Attempting to use escaping will not work.  The code

    set foo=bar\#baz

has a syntax error due to an incomplete escape because this is parsed as

    set foo=bar\

# Metacharacters by type of statement that supports a quoted value

* [Asset statements](Asset-statements): There are no special metacharacters.
    * Unquoted, metacharacters are backslash, and single and double quotes.
    * Double quoted, metacharacters are backslash and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  This
      turns off globbing.

* [Environment variable statements](Environment-variable-statements): At sign
  ("@"), due to package path expansion.
    * Unquoted, metacharacters are backslash, at sign, and single and double
      quotes.
    * Double quoted, metacharacters are backslash, at sign, and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No
      package expansion happens.

* <code>[retrieve](retrieve)</code>: Open square bracket "[", due to
  "[package]" name expansion.
    * Unquoted, metacharacters are backslash, open square bracket, and single
      and double quotes.
    * Double quoted, metacharacters are backslash, open square bracket, and
      double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No
      "`[package]`" name happens.

* <code>[command](command)</code>: At sign ("@"), due to package path
  expansion.
    * Unquoted, metacharacters are backslash, at sign, and single and double
      quotes.
    * Double quoted, metacharacters are backslash, at sign, and double quotes.
    * Single quoted, metacharacters are backslash and single quotes.  No
      package expansion happens.


# Examples

In the following, the interest is in syntax.  Many examples are not practical;
you hopefully don't have to deal with file names consisting of a single quote
character.

## Unquoted values

Valid:

    set      foo=bar
    set      foo=
    set      foo=\\bar
    resource \"bar
    resource \'bar
    resource \'bar\"
    resource foo\'bar
    resource include/*.h

Invalid:

    resource \bar    # Invalid escape, «b» is not a metacharacter
    resource bar\    # Incomplete escape
    resource bar"    # Unbalanced quotes
    resource b"a"r   # Quotes in the middle
    resource bar'    # Unbalanced quotes
    resource b'a'r   # Quotes in the middle
    resource \ bar   # Invalid escape, whitespace is not a metacharacter


## Double quoted values

Valid:

    set      foo="bar"
    set      foo=""
    set      foo="bar baz"
    set      foo=" "
    resource "bar\\baz"
    resource "bar\"baz"
    resource "\""
    resource "bar'baz"
    resource "'"
    resource "include/*.h" # Note: this *will* glob C header files
    set      foo="\@bar"   # Escape of «@» is specific to variable statements.

    # Literal newlines allowed.
    set      foo="bar
    baz"

Invalid:

    resource """            # Unbalanced quotes.
    resource "bar\'baz"     # No escaping of single quotes.
    set      foo="bar\nbaz" # C-style escapes not handled (yet)


## Single quoted values

Valid:

    set      foo='bar'
    set      foo=''
    set      foo='bar baz'
    set      foo=' '
    resource 'bar\\baz'
    resource '\\'
    resource 'bar\'baz'
    resource '\''
    resource 'bar"baz'
    resource '"'
    resource 'include/*.h' # This will *not* glob C header files
    set      foo='bar@baz' # «@» would not be expanded.

    # Literal newlines allowed.
    set foo='bar
    baz'

Invalid:

    resource '''         # Unbalanced quotes
    resource 'bar\"baz'  # No escaping of double quotes
    set      foo='\@bar' # No escaping of «@»
