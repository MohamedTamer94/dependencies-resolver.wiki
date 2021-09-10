## Building
To build the sources ( the core, cli, and gui modules ), please follow this steps:
1- Clone the source from github, by running the following command in gitbash
```
$ git clone https://github.com/MohamedTamer94/dependencies-resolver.git
```
2- Cd to the cloned directory & Build the source using gradle, note: you must have gradle installed!
```
$ cd dependencies-resolver
$ ./gradlew build
```
## Contributing
If you want to contribute to the sources, please follow the following steps
1- Fork the sources, and clone your fork
```
$ git clone https://github.com/USERNAME/dependencies-resolver.git
$ git remote add upstream https://github.com/MohamedTamer94/dependencies-resolver.git
```
2- Create a new branch that have the latest `dev` branch as base:
```
$ git branch NEW-BRANCH upstream/dev
```
3- Modify the sources, make sure the modifications works and compiles correctly
4- Commit and Push your changes to your repository:
```
$ git add .
$ git commit -m "COMMIT MESSAGE"
$ git push -u origin BRANCH-NAME
```
5- Create a new pull request against the `dev` branch, that have your branch as a base branch.