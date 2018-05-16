When folks first learn about Fig, they often mention
[Maven](https://maven.apache.org/).  Fig and Maven both have a lot of
overlap... but a lot of differences.  A lot of it comes down to personal
preference and values, but here's one take. 

* Fig just manages dependencies.  It's not coupled to any build tool.  There
  are people using Fig with Ant, Rake, Makefiles and shell scripts.  

* Fig is fast.  Really fast, if used with a fast build tool.  A user has
  reported of their clean build times going from 30 seconds down to 3 seconds,
  and incremental builds going from 3 seconds to 0.2 seconds.  In this case
  much of the speedup was due to switching from Maven to Rake, but Fig is not
  slowing it down.

* Fig plus a good build tool is predictable.  Don't make network connections
  unless the user [asks you to](Installing-and-updating).  A developer should
  not have to download dependencies just to clean their build directory.

* Fig is not just for Java.  For example, it is being used for native libraries
  (.so) and .NET assemblies (.dll).  It also takes care of other environmental
  issues with your build (e.g. to use this library you also need certain JVM
  args and ENV variables set).

* Maven has lots of features through plugins and conventions. Fig is more of a
  blank slate. Not sure whether that's a Pro or a Con, yet.

* Last, but certainly not least, Fig doesn't use XML.
