We try and release once per month and as soon as possible following each wicket release.

If there hasn't been a wicket release we will release a point release on the current stable branch.

# Steps to create New Version

Preliminaries:

We are assuming that the core-1.4.x pom.xml has a version of 1.4.15-SNAPSHOT and we are going to be creating the 1.4.15 release

First we set the start point on the current 1.4 trunk:

`git checkout core-1.4.x`

Second we create a local branch to stage the stable release into.

`git checkout -b core-1.4.15 core-1.4.x`

Third we edit the pom.xml and change **<wicket.version>** in the properties section to be **1.4.15**.

Fourth we change all of the pom versions to be **1.4.15**:

```text
mvn -Pnext-version -DnewVersion=1.4.15 versions:set
mvn -Pnext-version -DnewVersion=1.4.15 versions:commit
```

Fifth we check if there are any snapshot dependencies:

```text
find . -name pom.xml | while read POM; do grep -H SNAPSHOT $POM; done;
```

There will be some matches because there are projects that are currently disabled.  We are interested in modules that are reachable with SNAPSHOT artifacts present (they need to either be fixed if possible or commented out).

Sixth we build the release artifacts and stage them through oss.sonatype.org:

A) Build the core pom.xml artifact
```text
mvn -DperformRelease=true deploy
...
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] [gpg:sign {execution: sign-artifacts}]
GPG Passphrase: *******
....
```

B) Then the Java 5 artifacts: 

```text

cd jdk-1.5-parent
JAVA_HOME=/usr/lib/jvm/java-1.5.0-sun MAVEN_OPTS=-Xmx512m mvn -DperformRelease=true deploy
...
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] [gpg:sign {execution: sign-artifacts}]
GPG Passphrase: *******
....

```
C) Then the Java 6 artifacts:

```text
cd jdk-1.5-parent
JAVA_HOME=/usr/lib/jvm/java-6-sun MAVEN_OPTS=-Xmx512m mvn -DperformRelease=true deploy
...
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] [gpg:sign {execution: sign-artifacts}]
GPG Passphrase: *******
....

```

Seventh we close the staging repository and check that everything was uploaded properly using the oss.sonatype.org release account.

* `A` : Click on the **Staging Repositories** Link.
* `B` : Observe the two (2) rows.  One is the java 5 compiled artifacts and the other is the java 6 compiled artifacts.
* `C` : Check both repository check boxes and then click on **Close** to close the staging repositories.  
* `D` : In B if you select a row (not the url part) you can expand this section to check the uploaded content.

[[/dev/images/staging-repository.png]]

* In the first phase of closing a repository you assign a comment message that is emailed to the other repository users.
* This screen shows the second phase where the closing process is taking place.  If there are problems with the structure of the pom or versions it will be detected here and the close operation will fail.

[[/dev/images/closing-repositories.png]]

Eighth we commit any changes to the local **core-1.4.15** stable branch and tag the release:

```text
git commit -a
git tag -s wicketstuff-core-1.4.15 -m "wicketstuff-core-1.4.15 release tag"
```
Enter your GPG phass phrase to sign the tag using the same key used for the release

Ninth we push the release tag into github

```text
git push origin wicketstuff-core-1.4.15
```

Tenth we bump up the core-1.4.x pom version to **1.4.16-SNAPSHOT**:

```text
mvn -Pnext-version versions:set -DnewVersion=1.4.16-SNAPSHOT
```

Eleventh we commit the changes to the core-1.4.x branch and push them into github:

```text
git commit -a
git push origin core-1.4.x
```


