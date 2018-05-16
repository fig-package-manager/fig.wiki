# Packaging Clojure

One way of creating a Fig package for [Clojure](http://clojure.org) as an
example of packaging a Java library.

# Download the package contents

    wget -U "" http://repo1.maven.org/maven2/org/clojure/clojure/${VERSION}/clojure-${VERSION}.zip
    unzip clojure-${VERSION}.zip
    wget -U "" http://repo1.maven.org/maven2/org/clojure/clojure/${VERSION}/clojure-${VERSION}-sources.jar
    mv clojure-${VERSION}/clojure-${VERSION}.jar clojure.jar
    mv clojure-${VERSION}-sources.jar clojure-sources.jar

# `package.fig` contents

    resource clojure.jar
    resource clojure-sources.jar

    config default
        append CLASSPATH=@/clojure.jar
        append SOURCEPATH=@/clojure-sources.jar
    end

# Publishing

    fig --publish clojure/${VERSION}
