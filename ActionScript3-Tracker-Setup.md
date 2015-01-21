<a name="top" />

[**HOME**](Home) > [**SNOWPLOW SETUP GUIDE**](Setting-up-Snowplow) > [**Step 2: setup a Tracker**](Setting-up-a-Tracker) > [**Actionscript 3 Tracker**](as3-tracker-setup)

## Contents

- 1. [Overview](#overview)  
- 2. [Integration options](#integration-options)
  - 2.1 [Tracker compatibility](#compatibility)  
  - 2.2 [Dependencies](#dependencies)
- 3. [Setup](#setup)
  - 3.1 [Hosting](#hosting)
  - 3.2 [Maven](#maven)
  - 3.3 [Gradle](#gradle)
  - 3.4 [SBT](#sbt)

<a name="overview" />
## 1. Overview

The [Snowplow Actionscript 3 (AS3) Tracker](https://github.com/snowplow/snowplow-actionscript3-tracker) allows you to track Snowplow events from a Flash movie, Flex application or Adobe AIR application.

The Tracker is straightforward to setup.

Ready? Let's get started.

[Back to top](#top)

<a name="integration-options" />
## 2. Integration options

<a name="compatibility" />
### 2.1 Tracker compatibility

The Snowplow AS3 Tracker has been built, tested and compiled using the Adobe Flex 3.5 SDK, but is not dependent on Flex. You can use it in pure Actionscript projects.

It is compatible with Flash Player 9.0.124 and later.

[Back to top](#top)

<a name="dependencies" />
### 2.2 Dependencies

There are no external dependencies. The FlashBuilder project includes any necessary external classes, and the binary swc file is standalone, ready to be referenced in your AS3 code.

[Back to top](#top)

<a name="setup" />
## 3. Setup

<a name="hosting" />
### 3.1 Hosting

The Tracker is published to Snowplow's [hosted Maven repository] [maven-snplow], which should make it easy to add it as a dependency into your own Java app.

The current version of the Snowplow Java Tracker is 0.6.0.

<a name="maven" />
### 3.2 Maven

If you are using Maven for building your Java application, then add the following code into your `HOME/.m2/settings.xml` to be able to use this repository:

```xml
<settings>
  <profiles>
    <profile>
      <!-- ... -->
      <repositories>
        <repository>
          <id>com.snowplowanalytics</id>
          <name>SnowPlow Analytics</name>
          <url>http://maven.snplow.com/releases</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>true</enabled>
          </snapshots>
        </repository>
      </repositories>
    </profile>
  </profiles>
</settings>
```

Then add into your project's `pom.xml`:

```xml
<dependency>
    <groupId>com.snowplowanalytics</groupId>
    <artifactId>snowplow-java-tracker</artifactId>
    <version>0.6.0</version>
</dependency>
```

Done? Now read the [Actionscript 3 Tracker API](./ActionScript3-Tracker) to start tracking events.

[flash]: http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/
