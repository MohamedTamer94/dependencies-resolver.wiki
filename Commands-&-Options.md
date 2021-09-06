## Resolve Command
Resolves and downloads dependencies for the given dependency.

Syntax: `resolve [OPTIONS] -o [DIRECTORY]`
### Options
| Syntax      | Description |
| ----------- | ----------- |
| --artifactId <arg>      | The dependency's artifact ID, for example `test`. The artifact id must be provided unless the dependency option is provided |
| -c,--compress| Compresses all downloaded dependencies in one library file instead of writing multiple files for every dependency, if all dependencies are jar file, they are compressed in one jar file with the given artifact name, if any of the downloaded artifacts were an .aar, all the resources, assets, jni, and classes.jar of other aars would be written in one aar, jar dependencies would be added to the aar's classes.jar file |
| -d,--dependency <arg> | The dependency in gradle (Groovy, or Kotlin) syntax, i.e: `implementation 'com.test:test:1.0'` or `implementation("com.test:test:1.0")`. This acts the same as providing the artifact id, group id, and version options.|
|--filter-appinventor-dependencies|A flag to not include any dependency which appinventor already includes, to avoid Dx failure due to duplicate classes, this should be always used for appinventor component or extension development|
|--groupId <arg>|The dependency's groupId, for example `com.test` The group id must be provided as long as the dependency flag isn't provided|
|-h,--help| Prints the help message for the command|
|-j,--jarOnly| Downloads all dependencies as .jar files, if an aar dependency was found, its classes.jar file would be used. This should be used by extension developers until aar support is implemented|
|-o,--output <arg>| The output directory, can be an absolute path, i.e: `/path/to/dir`, or relative to the current directory i.e: `dir` |
|-r,--repository <arg>|Specifies custom repositories for the resolve task. Multiple repositories can be added by separating them with a space. This only applies to this resolve task, to apply it to all tasks, use the `add-repository` command|
|--type <arg>|The dependency type, this typically is `aar` or `jar`|
|-v,--verbose|Prints debug messages|
|--version <arg>| The dependency version, i.e: `1.0`. This must be used as long as the dependency option is not provided.
## Clean Command
Clears any local preferences, and deletes any cached libraries/POM files and merged aars/jars.

Syntax: `clean`
## Add Repository Command
Globally adds repository url, so it will be used for any further resolve / download task

Syntax: `add-repository --repository <URL>`
### Options
| Syntax      | Description |
| ----------- | ----------- |
|-r, --repository|The repository url, i.e: `https://maven.google.com/`|
## Add Repository Command
Globally removes a previously added repository url, it will no longer be used for any further resolve / download task. The command will be ignored if no url was added before.

Syntax: `remove-repository --repository <URL>`
### Options
| Syntax      | Description |
| ----------- | ----------- |
|-r, --repository|The repository url, i.e: `https://maven.google.com/`|