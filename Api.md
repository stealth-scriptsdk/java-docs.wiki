# Summary

The [Api Package](https://github.com/stealth-scriptsdk/java-api) is a very simple implementation of stealth external api.
As we speak it implements 389 of 404 api methods and ~ 30 custom methods. In order to test the communication with stealth the project includes 418 java unit tests. in order to run the unit tests its recommend to use a seperated stealth client with access to a local servuo server. The tests are unable to catch your local settings and just test communication by sending and exchanging packets. This might result in loss of items or mobiles ingame.

# 📦 Installation

## Download

Download the source code and use it as you want.

## Fork

Create a Fork of repository through git and add your own custom implementation.

## Maven

Create a new maven project on your own.

```xml
    <repositories>
        <repository>
            <id>github</id>
            <name>GitHub ScriptSDK Java Api</name>
            <url>https://maven.pkg.github.com/stealth-scriptsdk/java-api</url>
            <releases><enabled>true</enabled></releases>
            <snapshots><enabled>false</enabled></snapshots>
        </repository>
    </repositories>
```

Add this information to your pom.xml file and don´t forget to add your [ local personal access token](https://github.com/stealth-scriptsdk/java-docs/wiki/Github).

Install package through maven written by this [instruction](https://github.com/orgs/stealth-scriptsdk/packages?repo_name=java-api)

## Template

There is a simple example of using Api [here](https://github.com/stealth-scriptsdk/java-example). It alllows a very fast usage of script.

# Source

* [Github Repository](https://github.com/stealth-scriptsdk/java-api)
