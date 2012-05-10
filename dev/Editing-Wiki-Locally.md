The Github wiki is implemented using [[github/gollum|https://github.com/github/gollum#readme]].  For more complex editing it's possible to **git clone** the wiki and work locally.

# Clone Wiki

1. Click on [[Wiki|https://github.com/wicketstuff/core/wiki]]
2. Click on [[Git Access | https://github.com/wicketstuff/core/wiki/_access]]
3. Copy **writable** git location.
4. Clone the location like `git clone git@github.com:wicketstuff/core.wiki.git`

You can then ***pull** changes made online or via other peoples cloned repositories and **push** your work back to the central site.

# Install Github/gollum 

* Install gollum: `gem install gollum`
* Install Markdown support: `gem install rdiscount`

## Running Gollum

Then in the root of your cloned copy run `gollum` which will run a webserver on http://127.0.0.1:4567.  Note that the page content shown reflects 
the latest committed values for each file.  If you want to see what your latest changes would look like you need to `git commit` locally before you run`gollum`.

# Wiki Structure

* `/Home.md` This is the home page that appears when users click on the wiki link for [[wicketstuff/core/wiki | http://github.com/wicketstuff/core/wiki]].
* `/dev` This is the directory for topics related to wicketstuff/core development like releases and this document.
* `/projects` This is a directory for holding each projects top level pages.

## Project Pages

Each project should have its own page located in `/projects/ProjectName.md`.

Images for each project should be placed into the `/projects/images/project-parent/` directory.

The Home page `/Home.md` should be updated with a link to the project.

### Project Page Markdown Template

```text
# Project Name With White Space  (this shows up in the Pages listing as the name of the page)

Description of the project and a representative picture of the control:


[[/projects/images/project-parent/project-screenshot.png]]

# Maven Artifacts

* project-parent
* project
* project-examples

 
# Documentation

## Maven Stable
 ```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>project</artifactId>
    <version>1.4.14</version>
</dependency>

 ```

## Maven Development

 ```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>project</artifactId>
    <version>1.4-SNAPSHOT</version>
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

// Example in Java of how the component can be used.
 ```

## HTML
 ```html
<!-- HTML example of how the component can be attached to markup -->
<div wicket:id="grid"></div>
 ```

# Project Maintainers

The list of project maintainers.  A good starting point would be the contents of the project/pom.xml.  
Or it could list historical contributors.

# Source Code

## core-1.4.x Branch

Path on github to core-1.4.x version of the project files.

## master Branch

Path on githun to master version of the project files.
```

## Page Links

```text
[[ Link Label | Link ]]
```

The natural language version that you want displayed for the link is the first part.  The actual link is the second part.  

There is a single page namespace in Gollum so the second part if it is a page is the name of the page with dashes replacing spaces and no path info
and no file extension.

For example: Here is the [[Progress Bar Project | Progressbar ]] link.

```text
[[Progress Bar Project | Progressbar ]]
```

* `Progress Bar Project` is the label we want shown for the link.
* `Progressbar` is the name of the page we are linking to.  On the filesystem the path to the file is `/projects/Progressbar.md` but due to the single namespace we can refer to it directly.

## Image Example

Image resources can also be placed into any location in the directory structure.  I would recommend an `images` directory at each level in the heirarchy to keep things seperated.

They can then be referred to using an absolute name like: 
```text
[[/dev/images/example-image.png]]
```

Which renders like this:

[[/dev/images/example-image.png]]



