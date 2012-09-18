# Scala Extensions Project

This small project improves the syntax of Wicket models when using the Scala programming language.

[The blog post with the original idea.](http://technically.us/code/x/the-escape-hatch)

[The original announcement with more information](http://www.mail-archive.com/users@wicket.apache.org/msg40899.html)

[Samples](https://github.com/wicketstuff/core/blob/master/jdk-1.5-parent/scala-extensions-parent/wicket-scala-sample/src/main/scala/org/wicketstuff/scala/sample/HelloWicketWorld.scala)

You can set up a new Scala+Wicket project including this library with the following archetype (replace the archetypeVersion by the latest from [the maven repository](http://mvnrepository.com/artifact/org.wicketstuff.scala/wicket-scala-archetype)

    mvn archetype:generate -DarchetypeGroupId=org.wicketstuff.scala -DarchetypeArtifactId=wicket-scala-archetype -DarchetypeVersion=1.5-RC5.1

## Scala DSL for Wicket
This project now offers a Scala DSL for Wicket, originally from the Gamboa Project.
Add the trait DSLWicket to your page and check the features.