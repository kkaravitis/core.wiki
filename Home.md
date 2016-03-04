[[/dev/images/wicketstuff-logo.png]]

1. [Introduction](https://github.com/wicketstuff/core/wiki#introduction)
2. [Downloading Releases](https://github.com/wicketstuff/core/wiki#downloading-releases)
  1. [Current Stable Releases](https://github.com/wicketstuff/core/wiki#current-stable-releases)
  2. [Downloading Snapshot Releases](https://github.com/wicketstuff/core/wiki#downloading-snapshot-releases)
3. [Developer Information](https://github.com/wicketstuff/core/wiki#developer-information)
  1. [Reporting Issues](https://github.com/wicketstuff/core/wiki#reporting-issues)
  2. [Editing the Wiki](https://github.com/wicketstuff/core/wiki#editing-the-wiki)
  3. [Gaining Commit (Push) Access](https://github.com/wicketstuff/core/wiki#gaining-commit-push-access)
  4. [Current build status (Build Server)](https://github.com/wicketstuff/core/wiki#current-build-status-build-server)
  5. [Release Message](https://github.com/wicketstuff/core/wiki#release-message)
  6. [Toolchains](https://github.com/wicketstuff/core/wiki#toolchains)
  7. [Java Version](https://github.com/wicketstuff/core/wiki#java-version)
  8. [How to contribute a new project](https://github.com/wicketstuff/core/wiki#how-to-contribute-a-new-project)
  9. [Code Formatting](https://github.com/wicketstuff/core/wiki#code-formatting)
  10. [Naming convention for test cases](https://github.com/wicketstuff/core/wiki#naming-convention-for-test-cases)
  11. [Licensing](https://github.com/wicketstuff/core/wiki#licensing)
  12. [Git Workflow](https://github.com/wicketstuff/core/wiki#git-workflow)
  13. [Alternate Workflow](https://github.com/wicketstuff/core/wiki#alternate-workflow)
  14. [Helpful Git Commands](https://github.com/wicketstuff/core/wiki#helpful-git-commands)
  15. [Release Process](https://github.com/wicketstuff/core/wiki#release-process)
4. [Participating Projects](https://github.com/wicketstuff/core/wiki#participating-projects)

# Introduction

Wicket Stuff is a collection of open source projects for the Apache Wicket web framework created and maintained by the Wicket community. 

The core release is essentially a container into which developers place their project that ensures that regular releases are made that pair the projects to a specific wicket version.

The project acceptance criteria is very broad. So long as it is wicket related you are welcome to add in your module.  

Our release process allows end users an easy way to track a project relative to the wicket release cycle.

For example, if a user sees a org.wicketstuff:someproject artifact with a version of 1.4.16.1 they can know immediately that it is based on wicket 1.4.16 and that it is the first point release (the 1.4.16 version would have been the original release).

# Downloading Releases

Although all participating projects are released under the wicketstuff-core umbrella you need to specify the artifacts of interest individually (see the **[Participating Projects](https://github.com/wicketstuff/core/wiki#participating-projects)** section below for information on the artifact names).

Releases are available through [[maven central|http://repo2.maven.org/maven2/org/wicketstuff]] like this: 

```text
<dependency>
<groupId>org.wicketstuff</groupId>
<artifactId>phonebook</artifactId>
<version>1.4.19</version>
</dependency>
```

## Current Stable Releases

* 1.4.23 tracks Wicket 1.4.23 (released February, 2014)
* 1.5.10 tracks Wicket 1.5.10 (released September, 2013)
* 6.19.0 tracks Wicket 6.19.0 (released February, 2015)

All releases since 1.4.7 are available through [[maven central|http://repo1.maven.org/maven2/org/wicketstuff]] and [[oss.sonatype.org | https://oss.sonatype.org/content/repositories/releases/org/wicketstuff]]

1.5.x releases starting from 1.5-RC5.1 have renamed the artifact names to include a wicketstuff- or wicket- prefix.  This avoids confusion when inspecting the jars in the classpath where the wicketstuff and upstream jars would have had the same name.

```xml
<repository>
	<id>wicketstuff-core-releases</id>
	<url>https://oss.sonatype.org/content/repositories/releases</url>
	<releases>
		<enabled>true</enabled>
	</releases>		
</repository>
```

## Downloading Snapshot Releases

Presently there are three snapshot versions available:

* 7.0-SNAPSHOT that tracks wicket 7.0-SNAPSHOT
* 6.0-SNAPSHOT that tracks wicket 6.0-SNAPSHOT
* 1.5-SNAPSHOT that tracks wicket 1.5-SNAPSHOT
* 1.4-SNAPSHOT that tracks wicket 1.4-SNAPSHOT

They are available through the [[OSS Sonatype Snapshot Repository| https://oss.sonatype.org/content/repositories/snapshots/org/wicketstuff/wicketstuff-core/ ]].

You can use them by adding the following `<repository>` to your own projects `pom.xml`:

```xml
<repository>
	<id>wicketstuff-core-snapshots</id>
	<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>		
</repository>
```

# Developer Information

## Reporting Issues

Issues can be entered here: [[https://github.com/wicketstuff/core/issues]]

## Editing the Wiki

Changes to pages in this wiki can be modified by any github user.  Simple changes can be done using the edit and new page functionality within github.  

Inserting images needs to be done by checking out the wiki git repository (you will need push access to submit changes this way).  See [[Editing Wiki Locally | Editing-Wiki-Locally ]] for more instructions.

## Gaining Commit (Push) Access

Please send an email to the wicket developer mailing list with a subject of  **Wicket Stuff commit access** and your github.com username.

## Current build status (Build Server)
**New** build server: The current status of a build can be watched on Travis CI: https://travis-ci.org/wicketstuff/core/builds 

Because the project is public there is no login required.

While Travis is automatically triggered after every change in the git repository and also deploys the snapshot-artifacts to the maven repositories there is currently as an addition a Jenkins instance running under http://37.120.169.104/jenkins/job/wicketstuff/ which builds daily the Wicketstuff master branch along with the Maven-site and different reports (like Findbugs, CPD, code coverage, etc.)

**Outdated** build server: http://ci.wicketstuff.org (any developer with commit access can login if the user is a public member in the wicketstuff organization.)

## Release Message

When the wicketstuff-core project is released there is an announce message that is sent to the wicket users mailing list.  A part of this release message gives a brief summary of what has changed since the previous release.

We use the ```git shortlog``` command that prints out the commits of interest like this:

```text
git shortlog wicketstuff-core-1.4.17..wicketstuff-core-1.4.17.1

will show the changes between these two tags in a format like:

user.name (# of commits):
first line of first commit
first line of the second commit
...
first line of the nth commit
```

So the first line of your commit is important since it will appear in this listing.  It should be informative about the module that is effects and a brief note about the change.  If the user is interested they can lookup the full commit message and see the full details about the change.

Full documentation about releasing can be found at [[ Wicket Stuff Core Release Process | Wicket Stuff Core Release Process ]]

## Toolchains

To get rid of the distinction between JDK-versions on the folder level, the wicket-6x branch and all succeeding branches are now using [toolchains](https://maven.apache.org/guides/mini/guide-using-toolchains.html) (see [mailinglist](http://mail-archives.apache.org/mod_mbox/wicket-dev/201508.mbox/%3CCAMomwMoseQV4qTdfZxM=NyKVZEjYPOqRhS3S7ELzwcw31OuRfw@mail.gmail.com%3E) for more details). Thus you need to create a toolchains.xml in your .m2 directory in order to be able to compile wicketstuff.

The default JDK on the wicket-6x branch is version 1.6.
The default JDK on the master branch is version 1.7.

If you create a new project which is in need of a higher version than the default one, you can overwrite these settings in your pom.xml like this:

>     <properties>
>         <maven.compiler.source>1.8</maven.compiler.source>
>         <maven.compiler.target>1.8</maven.compiler.target>
>     </properties>



## Java Version (before using toolchains)

Wicket 1.4.x and wicket 1.5.x is compiled under Java 5 so the default is to have your project in the jdk-1.5-parent sub directory.

**NOTE:** When building a project under jdk-1.5-parent a new environment variable needs to be setup `JAVA_5_HOME`, which points to the `JDK_HOME` for your java 5 installation

If you project has Java 6 dependencies then it should be placed into the jdk-1.6-parent sub directory.    It is also possible to have split projects where some modules are Java 5 and others are Java 6.

The contract is that we build Java 5 modules first and then Java 6.

Wicket 6.x will be compiled using Java 6 so there will not be a jdk-1.5-parent folder but there will be a jdk-1.6-parent and jdk-1.7-parent sub directory.

Wicket 7.x will be compiled using Java 7 / Servlet 3 API so there will be a jdk-1.6-parent and jdk-1.7-parent sub directory - jdk-1.5-parent folder is dropped ot.

## How to contribute a new project

Create a new subdirectory to contain your project artifacts.  The suggested structure is:

* `/yourproject-parent` with a **pom** packaging.
* `/yourproject-parent/yourproject` with a **jar** packaging
* `/yourproject-parent/yourproject-examples` with a **war** packaged web application that demonstrates your project.

The **preferred** naming convention for folders is to not include _wicket _or _wicketstuff_ in the title, just a descriptive name. 
**BUT** remember to **prefix** the **artifactId** of your JAR module with _wicketstuff-_. If you want to prefix all of your artifacts, please do it.

i.e. not wicketstuff-datatable-autocomplete but datatable-autocomplete.

i.e. ```<artifactId>wicketstuff-datatable-autocomplete</artifactId>```

Then edit the **modules** section of the `pom.xml` to include the top level directory of your project.  This is what tells the core build process to also process your module and is what will get your project included in the SNAPSHOT and release versions of wicketstuff-core.


## Code Formatting

In April 2011 the wicketstuff committers decided to unify the code formatting of the different wicketstuff projects (see the [discussion](http://mail-archives.apache.org/mod_mbox/wicket-dev/201104.mbox/%3CBANLkTinmpWCDfY5a2MMgVBQX%2BAcFtxrung%40mail.gmail.com%3E) and the [voting](http://mail-archives.apache.org/mod_mbox/wicket-dev/201104.mbox/%3CBANLkTimLkcsveBnJCwixYZ0R8bz-wtJmyQ@mail.gmail.com%3E) if you are interested in the details). This should be applied to existing and future projects too.

The main rule is: we follow [Apache Wicket style of formatting](https://cwiki.apache.org/confluence/display/WICKET/Wicket+Source+Code+Style)+clean up in java files. In xml, html, js, css files tab is used for indentation.

These rules are currently not enforced/checked by an automated process. The main reason behind this is that contributors can use different kind of developer environments so the repo is kept IDE independent (no IDE specific files in locations where they would be picked up automatically). Devs can provide/use IDE specific settings in the config directory of the repo.

To keep the code consistent from time to time the whole java code is reformatted. These formatting changes are committed/pushed separately without any functional change.


## Naming convention for test cases 

By default test cases for Wicket Stuff modules must have a class name ending with **Test**. If you need to use a different name you can specify a different name pattern in your pom with plugin _maven-surefire-plugin_.


## Licensing

Wicket is Apache licensed, but Wicket Stuff is not. Anyone is free to contribute and the various modules are licensed under whatever terms their authors choose. This enables authors to use some cool libraries that can never be used in Wicket Core or Wicket Extensions because their licenses are incompatible the ASF one.  The pom.xml of your project is the place to set the license.  By default your project will be licensed under the Apache 2 license (this is inherited from the root pom.xml). Override this setting in your parent pom if you want a different license.

## Git Workflow

The main git documentation is here:
[[http://git-scm.com/documentation]] (If you have an hour the Linus Torvalds video is fun)

We are using the same topology that we used with subversion.  There is a central server (github) that has the repository and then each developer has a local working copy where they make their changes.  The difference is that in git each 'working copy' on the developers computer is a full copy of the remote repository with all of the commit, branch and tag history.

```text
Developer Git:                               GitHub

Local Branch
(core-1.4.x)     
       |
      \ /                      
Remote Branch                    -->          Local Branch 
(remotes/origin/core-1.4.x)                   (core-1.4.x)
```

From your local repository you can 'pull' changes from the GitHub Local Branch into your Remote Branch and then merge those changes into your Local Branch.

If you are a committer then you can 'push' the changes (possibly several commits) you have made on your Local Branch through to GitHub which will update both your Remote Branch (a copy of the github local branch) and the GitHub Local Branch.

**Important**  Git has many tools for altering the commit history of a branch.  While these are useful for local work they should not be used on the github published branches themselves. 

This is because if you change the commit history of a branch that has been shared with others it will break all of those users the next time they pull down new changes.

## Alternate Workflow

You can **fork** the project in github, make your changes and then create a pull request from your fork of the project.

## Helpful Git Commands

Some useful git commands are located on the [[Helpful-Git-Commands]] page.

## Release Process

Development proceeds along the **core-1.4.x** and **master** branches.  On at least a monthly basis a release is cut on each branch.  

As a developer you don't need to care about what the next release is.  Once you commit changes they will be included automatically in the **next** release on that branch.

The release version will match the current wicket release if the wicket release is new.   Otherwise it will be a point release like 1.4.9.1 which still matched wicket 1.4.9 but included wicketstuff core changes committed after 1.4.9 was released.

# Participating Projects

(This is copied from the pom.xml initially, Developers please edit this page for your project and create a better name and link to your project page)

* [[Annotation | Annotation ]] - Library to mount pages via Java annotations.
* [[Annotation Event Dispatcher | AnnotationEventDispatcher]]
* [[ Artwork | Artwork ]]
* [[Async tasks | Async tasks]] - Allows managing of background processes.
* [[Autocomplete Tag It | Autocomplete TagIt ]] - Integrates the jQuery UI widget Tag-it!
* [[ BrowserId | BrowserId ]] - Integrates Mozillas BrowserId. A secure, distributed, and easy to use identification system.
* [[Calendar Views | CalendarViews]]
* [[Client and Server Validation | ClientAndServerValidation ]]
* [[Closure Compiler | ClosureCompiler]]
* [[ Common Serializer | CommonSerializer ]]
* [[ Console | Console ]] - Provides support for executing code dynamically at runtime. Intended for debugging and testing purposes.
* [[Context | Context ]] - Library to locate the components/models/modelsobjects in the hierarchy tree
* [[Datatable Autocomplete | Datatable-Autocomplete ]] - Autocomplete using a datatable to show the options and the data coming from an in memory index (Trie).
* [[ DataTables | DataTables ]] - Integrates the jQuery plug-in DataTables.
* [[ DataStores | DataStores ]] - Different implementations of Wicket's IDataStore interface.
* [[ DDCalendar | DDCalendar ]]
* [[ Editable Grid | Editable-Grid]] - Editable Grid with Add/Edit/Delete Functionality all at once
* [[ Eidogo | Eidogo ]]
* [[ Facebook | Facebook ]] - Integrates the Facebook social plug-ins.
* [[ Fast Serializer | FastSerializer ]]
* [[ Fast 2 Serializer | FastSerializer2 ]]
* [[ Fixed Feedback | FixedFeedback ]]
* [[ Flot | Flot ]]
* [[ GAE Initializer | Google AppEngine Initializer ]] - Auto-configures a Wicket application to be runable at Google AppEngine.
* [[Google Charts | GoogleCharts]] - Allows creation of charts using the Google Chart API.
* [[Google Maps v2 | GMap2 ]]
* [[Google Maps v3 | GMap3]] - Component for using Google Maps v3 in Wicket 6 applications.
* [[Html5 | Html5 ]] - Some simple components and behaviors to support HTML5.
* [[Html Compressor | HtmlCompressor ]] - to minify html markup.
* [[In Method Grid | InMethodGrid]] - A pageable data grid component with editable cells, fully ajaxified.
* [[Input Events | InputEvents]]
* [[ Jasper Reports | JasperReports ]]
* [[ JavaEE Inject | Java-EE-Inject ]] - Provides integration through Java EE 5 resource injection
* [[ JEE Web Integration | JEE-Web-Integration ]] - Used to embed JEE web components into Wicket markup.
* [[ JqPlot | JqPlot-Plugin-Integration ]] - A Versatile and Expandable jQuery Plotting Plugin.
* [[ JQuery | JQuery]]
* [[ JSLibraries | JSLibraries]]
* [[ JSR-303 | JSR303 ]] 
* [[ jWicket | jWicket ]]
* [[ Kryo Serializer | KryoSerializer ]]
* [[ Kryo 2 Serializer | Kryo2Serializer ]]
* [[ Lazymodel | LazyModel ]] - Compile-time type safe models.
* [[ Lightbox2 | Lightbox2-Plugin-Integration ]] - Lightbox is a simple, unobtrusive script used to overlay images on top of the current page.
* [[ Logback | Logback ]] - Classes that can help with using wicket and logback together.
* [[ Maven Support | MavenSupport ]]
* [[ MBean View | MBeanView ]] 
* [[ Minis | Minis ]] - A collection of assorted components and behaviors that are too small to warrant their own project.
* [[ Misc | Misc ]] - In 1.5 this module was merged into [[Minis]].
* [[ ModalX | ModalX]] - Lightweight framework for ModalWindow extensions simplifying modal form definition.
* [[ Mootools Meiomask | Mootools-Meiomask-Plugin-Integration ]]
* [[ Mount | Mount ]]
* [[ Multi-Line Text Input | MultiTextInput ]]
* [[ Nashorn Integration | NashornIntegration ]] - Run JavaScript on server side with access on Java objects
* [[ Object Auto Complete | ObjectAutoComplete ]] 
* [[ Open Layers | OpenLayers ]]
* [[ Open Layers 3 | OpenLayers3 ]]
* [[ OSGi | OSGi ]]
* [[ Phonebook | Phonebook ]]
* [[ POI Integration | POI ]]
* [[ Plugin | Plugin ]]
* [[ Portlet | Portlet ]]
* [[ Progress Bar | Progressbar ]] - A progress bar component.
* [[ Prototype | Prototype ]] - Deprecated project (since Wicket 1.5).
* [[ Push | Push ]]
* [[ Scala Extensions | ScalaExtensions ]] - Improves the syntax of Wicket models when using the Scala programming language.
* [[ Scriptaculous | Scriptaculous ]]
* [[ Security | Security ]]
* [[ Select 2 | Select2 ]] - Bridges Apache Wicket with [Select2](http://ivaynberg.github.io/select2/) components
* [[ Servlet 3 | Servlet2 ]]
* [[ Shiro Security | ShiroSecurity ]] 
* [[ Simile Timeline | SimileTimeline ]]
* [[ Site Map XML | SiteMapXML ]]
* [[ SpringReference | SpringReference ]] - Alternative to @SpringBean for integrating wicket with spring.
* [[ Stateless | Stateless ]]
* [[ Theme | Theme ]]
* [[ Tiny MCE 3 | TinyMCE3 ]] - Adds support for WYSIWYG editing (using [TinyMCE](www.tinymce.com/) 3) to Wicket
* [[ Tiny MCE 4 | TinyMCE4 ]] - Adds support for WYSIWYG editing (using [TinyMCE](www.tinymce.com/) 4) to Wicket
* [[ Twitter | Twitter ]] - Contains Wicket components and behaviors to use the Twitter widgets.
* [[ UI Serializer | UISerializer ]]
* [[ UrlFragment | UrlFragment ]] - Bookmarkable AJAX components.
* [[ Wicket7 | Wicket7 ]] - Provides implementations of Wicket core interfaces based on JDK7 goodies.
* [[ Wicket REST annotations | Wicket-REST-annotations ]] - Provides support to implement REST API/services with Wicket.
* [[ YAV | YAV ]]
* [[YUI | YUI ]]
* [[Whiteboard | Whiteboard ]] - Whiteboard which provides drawing and synchronization capabilities