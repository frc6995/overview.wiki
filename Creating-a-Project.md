# Introduction
This is how to create a new WPILib project that
* builds in Eclipse
* Is stored in a Git Repository
* can be pulled/pushed in Git
* Is in github.com/frc6995
# Requirements
Make sure:
 1. The JDK is installed
 2. The team number is set properly in WPILib preferences
 3. You have the most recent FRC Update Suite installed
 4. You can typoe
# Steps
1. Create empty git repository on Github.
* Create a README.md
* Create a license file.
2. Clone repo locally in Eclipse

3. Generate a new project in RobotBuilder

3.1 Make sure to set the project name and team number correctly.

3.2 Note that for FRC 2019 the Java package structure has changed and RobotBuilder is outdated, so uncheck the "Use Default Java Package" checkbox and change the "Java Package" property to "org.usfirst.frc.team{team#}"

3.3 Add a subsystem named "Drivebase" to the subsytems folder of the robot tree. This is to ensure the subsystems folder gets created and the references to it do not return null.

3.4 Save project in the local file path of the cloned repository. It should be located on Windows at C:\Users\{user}\git\{repoName} where {user} is your username and {repoName} is the name of the cloned repository.

3.5 Change the "Eclipse Workspace" property to "Use path relative to the RobotBuilder save file"; it should automatically change to .\

3.6 Click "Java" to export it to the Git repository.

4. In Eclipse, click File > Open Projects from File System. In the wizard, click directory and choose the file path of the repository and click OK. It should find a project with your robot name. Select that and click Finish.
5. Make sure you have the JDK.
6. In Eclipse, make sure you are focused on Robot.java and click Run > Run as > WPILib Java Deploy. It should build. 