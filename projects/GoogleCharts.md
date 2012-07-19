# Google Charts Project

The Google Charts Project allows creation of charts using the [[Google Chart API | http://code.google.com/apis/chart/ ]].

[[/projects/images/googlecharts/venn.png]] [[/projects/images/googlecharts/hello-world.png]] [[/projects/images/googlecharts/line.png]] [[/projects/images/googlecharts/bar.png]]

# Maven Artifacts

* googlecharts-parent
* googlecharts
* googlecharts-examples

 
# Documentation

## Maven Stable
```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>googlecharts</artifactId>
    <version>1.4.20.1</version>
</dependency>

```

## Maven Development

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>googlecharts</artifactId>
    <version>1.5-SNAPSHOT</version>
</dependency>

<repository>
	<id>wicketstuff-core-snapshots</id>
	<url>ttps://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>		
</repository>
```

## Java
```java
      data = new AbstractChartData(ChartDataEncoding.TEXT, 100) {

            public double[][] getData() {
                return new double[][]{{100, 80, 60, 30, 30, 30, 10}};
            }
        };

        provider = new ChartProvider(new Dimension(200, 100), ChartType.VENN, data);

        add(new Chart("venn", provider));
```

## HTML
```html
<div wicket:id="venn"></div>
```

## Result
[[/projects/images/googlecharts/venn.png]]

# Project Maintainers

Daniel Spiewak

# Source Code

## core-1.4.x Branch

Path is: [[/jdk-1.5-parent/googlecharts-parent | https://github.com/wicketstuff/core/tree/core-1.4.x/jdk-1.5-parent/googlecharts-parent ]]

## master Branch

Path is: [[/jdk-1.5-parent/googlecharts-parent | https://github.com/wicketstuff/core/tree/master/jdk-1.5-parent/googlecharts-parent ]]
