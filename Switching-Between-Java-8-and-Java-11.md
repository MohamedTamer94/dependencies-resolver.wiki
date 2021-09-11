Extension development requires Java 8 for compiling extensions, yet, this library runs only starting from Java 11, because of the fact JavaFX classes is currently supported starting from Java 11, support for previous versions were deprecated.

This guide explains a quick overview about using multiple java versions, either manually, or using SDKMAN.

### Switching between java 8 and 11 using SDKMAN (Recommended)
SDKMAN provides an easy to use command line app to install and switch between different versions of a software.

This is the steps to install and run it on your device.

1- (If you are on mac or linux, skip this step), if you are on windows, you will need to use git bash for the installation, gitbash supports all the commands required by sdkman, except for the `zip` command, you can download it from [here](https://sourceforge.net/projects/gnuwin32/files/zip/3.0/zip-3.0-bin.zip/download?use_mirror=netix), after it downloads, extract the zip file and save it to the directory you prefer, and add the path to the `bin` file extracted in that directory to the `PATH` variable, for example: `C:\zip\bin`. Use `which zip` to verify the installation.

2- To install SDKMAN itself, you just need to run the following commands:
```
$ curl -s "https://get.sdkman.io" | bash
$ source "$HOME/.sdkman/bin/sdkman-init.sh"
```
To ensure the installation has succeeded, run the following command:
```
$ sdk help
```
If it works, so you have installed sdkman correctly!

3- Install Java 8 and 11
```
$ sdk install java 11.0.12-open
$ sdk install java 8.0.302-open
```

4- To use java 8 in the current shell:
```
$ sdk use java 8.0.302-open
$ java -version
```

5- To use java 11 in the current shell:
```
$ sdk use java 11.0.12-open
$ java -version
```
### Switching Between Java 8 and 11 manually
You can switch manually between both Java versions using the following procedure:

1- Download the binary files for both java 8 and 11, you can download them from [oracle java downloads](https://www.oracle.com/java/technologies/javase-jdk16-downloads.html) or [adoptopenjdk downloads](https://adoptopenjdk.net/installation.html).

2- Extract the downloaded zip for the JDK binaries to a directory you like, we assume `C:\Program Files\java-11` and `C:\Program Files\java-8` in this guide.

3- If you are on windows, append the path to the extracted binaries for java 8 to the system environment variable `PATH` from the system properties, for example `C:\Program Files\java-8\bin`.
If you are on a different OS, run the following command in the terminal
```
export PATH=$PATH:/path/to/java-8/bin`
```

4- Open a new terminal, when you run `java -version`, it should report back it's java 8.

5- When you want to use java 11, start a non administrative terminal ( it should be gitbash if you are on windows ), and run the following :
```
export PATH=$PATH:/path/to/java-11/bin`
```

6- Now, run `java -version`, it should report back it's java 11.