Typically, Android and Java library developers publishes their libraries on a maven repository (i.e:
MavenCentral), which makes it simple for developers to import on their projects using a java build
system, such as gradle or maven. Unfortunately, importing libraries when developing an extension or
component for MIT AppInventor or any of its distributions are limited into using its JAR file (or
additionally .aar and .so library files for components). So, using maven artifacts is in fact
impossible, unless collecting and downloading the dependency library file and all of its required
dependencies one by one, which is indeed a lengthy process and could result in missing libraries,
causing a NoClassDefFoundError or compile errors.

Dependency resolver is a CLI which supports resolving and downloading dependencies given a maven
artifact, without having to download them all one by one.