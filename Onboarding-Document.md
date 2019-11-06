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

          Here is what my terminal looks like:<img width="484" alt="Screen Shot 2019-11-06 at 2 44 48 PM" src="https://user-images.githubusercontent.com/20115134/68332024-07940880-00a4-11ea-941e-488fefbe3014.png">

     * Download your [Java JDK](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (this might require account creation, but it is complimentary)

     * The resulting JAR file will be in Topsoil/app/build/libs with the name topsoil-[version].jar. (Typically the largest one)<img width="1156" alt="Screen Shot 2019-11-06 at 2 46 51 PM" src="https://user-images.githubusercontent.com/20115134/68332172-4de96780-00a4-11ea-844b-6be060779b38.png">

     * Open jar file by double-clicking or typing “ java -jar topsoil-[version].jar” into the command line



          





