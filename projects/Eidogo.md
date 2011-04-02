# Eidogo Project

## About

The [[EidoGo Player|http://eidogo.com/source]] is a SGF viewer and editor for go game (also called baduk, igo or weiqi).
Original player is entirely client-side.

Wicket-Eidogo (this project) aims to allow Wicket developper to easily include a go player in their Wicket pages.

## Licence

This project is under [[GNU Affero General Public License v3+|http://www.gnu.org/licenses/agpl.html]] You MAY use it for any purpose (including commercial) but you MUST provide source and any modifications you made even you use it only on server side.

## Features

* Displays a SGF editor
* Load server based SGF file
* Easy use in Wicket framework

## Maven Artifacts

* wicket-eidogo-parent
* wicket-eidogo

## Maven Stable
```xml
<dependency>
	<groupId>org.wicketstuff</groupId>
	<artifactId>wicket-eidogo</artifactId>
	<version>[version]</version>
</dependency>
```
**NOTE: this is not currently available. Please wait for next wicketstuff release or get source.**

## Maven Development
```xml
<dependency>
	<groupId>org.wicketstuff</groupId>
	<artifactId>wicket-eidogo</artifactId>
	<version>1.4-SNAPSHOT</version>
</dependency>

<repository>
	<id>wicketstuff-core-snapshots</id>
	<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>
</repository>
```

## Java

```java
	// Add an example of eidogo player.
	Eidogo eidogo = new Eidogo("eidogo", "/sgf/example.sgf");
	eidogo.setShowComments(true);
	eidogo.setShowGameInfo(true);
	eidogo.setShowOtions(true);
	eidogo.setShowPlayerInfo(true);
	eidogo.setShowTools(true);
	add(eidogo);

```
## HTML
```html
<div wicket:id="eidogo"></div>
```

## Result
[[/projects/images/Eidogo/example.png]]

## Project Maintainers

[[Isammoc|https://github.com/Isammoc]]

## Source code

### core-1.4.x Branch

Path is: [[/jdk-1.5-parent/eidogo-parent|https://github.com/wicketstuff/core/tree/core-1.4.x/jdk-1.5-parent/eidogo-parent]]

### master Branch

Path is: [[/jdk-1.5-parent/eidogo-parent|https://github.com/wicketstuff/core/tree/master/jdk-1.5-parent/eidogo-parent]]
