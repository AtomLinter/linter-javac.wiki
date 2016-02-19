To configure `linter-javac` per project, we currently recommend the use of the [project-manager]-package. With this you're able to create project-specifc config-files allowing you to set the config-settings of your packages like `linter-javac`. 

In the past there were `.classpath`-files (see the [Readme][readme-classpath]) introduced to allow you configuring at least the classpath-settings per project on a distributable file-base. Unfortunately their file-format does not match the elder Eclipse based `.classpath`-files which may lead to problems.

Therefore we're going to change this mechanism in the future.



[project-manager]: https://atom.io/packages/project-manager
[readme-classpath]: https://github.com/AtomLinter/linter-javac/blob/master/README.md#classpath