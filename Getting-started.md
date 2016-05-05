# Installing Scorex

This page shows how to download, install and run a Scorex application.

## Prerequisites

Scorex requires Java 1.8. If you don’t have the JDK, you have to install it from [Oracle`s JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) Site.

## Modules
Scorex is very modular and consists of several JARs containing different features.



## Adding Scorex to your project

To include Scorex in an existing project use the library published on Maven Central. For sbt projects add the following to your build definition - build.sbt or project/Build.scala:

    libraryDependencies ++= Seq(
      "org.consensusresearch" %% "scorex-basics" % "1.+",
      "org.consensusresearch" %% "scorex-consensus" % "1.+",
      "org.consensusresearch" %% "scorex-perma" % "1.+",
      "org.consensusresearch" %% "scorex-transaction" % "1.+"
    )