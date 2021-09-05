To resolve dependencies for an artifact using the CLI, you should run the following command in your
favorite terminal:
```
java -jar /path/to/dependencies-resolver-version-all.jar --groupId <GROUPID> --artifact <ARTIFACTID> --version <VERSION> -o <OUTPUTDIR>
```
Or using gradle syntax:
```
java -jar /path/to/dependencies-resolver-version-all.jar --dependency "implementation 'com.test:test:1.0'" -o <OUTPUTDIR>
```
Note that the quotes beside the gradle dependency is to escape the spaces so they aren't treated as one argument.

After executing the command, wait until parsing and downloading is finished, in case an unexpected error occurs while parsing or downloading, please report it to us.

When execution finishes, you should find all your dependencies downloaded in the output directory.
Please read the Option dependencies for more information about every option and how you could be using it.
