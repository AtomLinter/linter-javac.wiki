Here you find some useful information - feel free to improve.

## News :postal_horn:

We're planning a rewrite of 'linter-javac' in ECMAScript - leave some :thought_balloon: ➜ [ISSUE #76][rewrite-issue] :tada:

## Configuration Settings

[[javacExecutablePath]] - Path to your `javac`-executable, will be called to lint  
[[additionalClasspaths]] - Additional Classpaths, will be merged into additional classpath-settings  
[[additionalJavacOptions]] - Additional Javac Options, will be inserted into the javac-call  
[[classpathFilename]] - The Classpath-Filename, will be used to identify our classpath-files  
[[javacArgsFilename]] - An Additional Javac Argsfile, will be appended to the javac-call  
[[verboseLogging]] - Enables verbose logging of all linting-steps, useful to proof the functionality of linter-javac

## Frequently Asked Questions

[[How to find out if my Java-environment is properly working for linter-javac?]]  
[[How to configure linter-javac (and its classpath-settings) per project?]]


[rewrite-issue]: https://github.com/AtomLinter/linter-javac/issues/76