# Installing Scorex

This page shows how to download, install and run a Scorex application.

## Prerequisites

Scorex requires Java 1.8. If you don’t have the JDK, you have to install it from [Oracle`s JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) Site.

## Adding Scorex to your project

To include Scorex in an existing project use the library published on Maven Central. For sbt projects add the following to your build definition - build.sbt or project/Build.scala:

    libraryDependencies ++= Seq(
      "org.consensusresearch" %% "scorex-basics" % "1.+",
      "org.consensusresearch" %% "scorex-consensus" % "1.+",
      "org.consensusresearch" %% "scorex-perma" % "1.+",
      "org.consensusresearch" %% "scorex-transaction" % "1.+"
    )

Scorex is the modular framework, and you may need all of these packages, or just few of them. You may read more about Scorex modules [here](https://github.com/ScorexProject/Scorex/wiki/Overall-Design).