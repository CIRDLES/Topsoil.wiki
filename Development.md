Setup
=====

Windows
-------

As the Gradle task `busterTest` does not work under Windows, we recommend that
contributors using Windows install Ubuntu on a virtual machine and use the
instructions below.

Ubuntu
------

### Install Java 8 with NetBeans

Go here to download, then follow the installation instructions.

### Install Node.js

As the Gradle build will have issues if you follow a normal sudo install for node.js, use one of the install scripts listed at this link (First one should work just fine):

### Install PhantomJS and BusterJS

``` bash
npm install -g buster phantomjs
```

### Install Gradle

As the Ubuntu repos do not point to the most up to date version of
Gradle you must add a repo that is up to date.

``` bash
sudo add-apt-repository ppa:cwchien/gradle
sudo apt-get update
sudo apt-get install gradle
```

### Fork and clone Topsoil


``` bash
git clone https://github.com/YOUR_USERNAME/Topsoil
cd Topsoil
gradle clean build busterTest # should succeed
```
