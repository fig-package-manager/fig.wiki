# Package Grammar / Statement Descriptions

# Grammar summaries

See [v0](v0-grammar), [v1](v1-grammar), and [v2](v2-grammar) grammars, plus
[expansions](expansions) and [v1 grammar quoting](v1-grammar-quoting).

# Publishing vs runtime statements

One point of frequent confusion revolves around which statements are concerned
with publishing packages, and which are for downloading packages and otherwise
modifying the Fig environment.  The same [package definition
file](Package-definition-file) can contain both publish (e.g., `append`,
`resource`) and download (e.g., `include`) statements, but you may not want to
use the same dependency file for both publishing a package and specifying that
same package's dependencies, since for example its "build-time" dependencies
may differ from its "include-time" dependencies.  Multiple config sections may
be helpful in organizing these concerns.

## Statements solely related to package creation.

* <code>[grammar](grammar)</code>
* [asset](Asset-statements)

## Statements solely related to runtime effects.

* <code>[command](command)</code>
* <code>[retrieve](retrieve)</code>
* [environment variable](Environment-variable-statements)

## Statements for both publish and run time.

* <code>[config](config)</code>
* <code>[override](override)</code>
* <code>[include](include)</code>
* <code>[include-file](include-file)</code>
