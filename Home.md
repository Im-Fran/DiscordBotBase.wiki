# DiscordBotBase
Just a simple Discord Bot Base which contains some cool features to make your life easier:
* Custom Embed Builder
* Module, Command, Cooldown Commands and Console Commands system
* Plugins system (without the need to restart the bot)
* Custom config handler

# Installation

Repository
> Feel free to change the comment and the id of the repo.
```xml
<!-- TheProgramSrc -->
<repository>
    <id>theprogramsrc</id>
    <url>https://repo.theprogramsrc.xyz/repository/maven-public/</url>
</repository>
```
<br>

![Latest Snapshot](https://img.shields.io/nexus/s/xyz.theprogramsrc/DiscordBotBase?label=Latest%20SNAPSHOT&server=https%3A%2F%2Frepo.theprogramsrc.xyz)
![Latest Release](https://img.shields.io/nexus/r/xyz.theprogramsrc/DiscordBotBase?label=Latest%20RELEASE&nexusVersion=3&server=https%3A%2F%2Frepo.theprogramsrc.xyz)


Dependency:
> Replace `$VERSION` with the latest version (We recommend you to use the latest RELEASE but feel free to use any of those).
```xml
<!-- DiscordBotBase -->
<dependency>
    <groupId>xyz.theprogramsrc</groupId>
    <artifactId>DiscordBotBase</artifactId>
    <version>$VERSION</version>
    <scope>provided</scope>
</dependency>
```