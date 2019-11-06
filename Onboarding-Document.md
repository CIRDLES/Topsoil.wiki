# Welcome to the Topsoil team!!

## Step 1: Clone Topsoil from GitHub

1. Navigate to the [Topsoil GitHub Repo](https://github.com/CIRDLES/Topsoil)
2. copy and paste this into your terminal: 

`git clone https://github.com/CIRDLES/Topsoil.git` 

## Step 2: Utilizing Topsoil

There are a few different ways to display and utilize the topsoil repository on your computer. If you’re using an integrated development environment (IDE), the project import process will depend on which one you have. 

Topsoil uses Gradle as a build tool. The main class of Topsoil is located in Topsoil/app/src/main/java/org/cirdles/topsoil/app/ and is called MainWindow.java.

1. Terminal (classic)
     * Once you have the source code, navigate to the root directory in a terminal and execute the command
`./gradlew build`. This will import the required resources and build Topsoil. 
     * After that, you can create a JAR file by running `./gradlew jarWithDependencies`.

          Here is what my terminal looks like:




