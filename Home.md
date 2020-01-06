# PIDESCO Modular Java Conventions Checker
This component analyses java files through Abstract Syntax Trees (ASTs) in order to warn about Java Convention violations. Each violation can be added and removed from the component as plug-ins without altering the component's code.

## How to use
Have this component and Project Browser activated in your plug-ins tab in PIDESCO's run configurations. Then, activate the view through the Views menu, and/or click the newly opened tab. The tab must've been opened AT LEAST ONCE during runtime in order for the Conventions Checker to be 100% operational.

By default, you can then select multiple files (or just one file) from the Project Browser view to analyse them in the Conventions Checker. Select the conventions you want to check, then hit "Run Checker". The detected problems are printed in the console, and they are also saved in a Multimap.

## How to extend
Different convention checking behaviours are packaged by individual modules. The parser delegates analyses to these modules, and they then report problems if they find them. A good example is provided in pt.iscte.pidesco.conventions.extTest.

1. Create a new plug-in project and define pt.iscte.pidesco.conventions.xtraconventions as an extension;

2. Implement pt.iscte.conventions.problems.ProblemType on a Class. Don't forget to point to it in the Extensions;

3. Import this component's exported modules as needed;

4. Add your new plug-in on pidesco's run configuration;

5. You should see your new problem(s) on the Java Conventions Checker plug-in, and once you run the checker and if your problems are detected, it'll register them.

## Provided services
The Conventions Checker provides the following services:

1. void addFilesToAnalyze(String[] absoluteFilePaths) - Allows your plug-in to add files to the Conventions Checker. Notice that the list that it adds to is unique, and does not replace any selected files from the Project Browser.

2. List<Problem> getFileProblems(String absoluteFilePath) - Allows your plug-in to get a list of problems that the Conventions Checker detected in a file.

3. HashMap<ViolationType, Button> getAvailableProblems() - Allows your plug-in to interact with the available convention checking modules and the buttons associated to them in the Conventions Checker GUI.

## Limitations
The Conventions Checker doesn't like to do things if you don't wake it up first. Make sure you've activated it before doing anything.

It's currently limited to AST node analysis and does not natively support combinations of node/raw code analysis.