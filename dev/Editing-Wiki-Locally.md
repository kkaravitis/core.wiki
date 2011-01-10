The Githib wiki is implemented using [[Gollum|https://github.com/github/gollum#readme]].  For more complex editing its possible to **git clone** the wiki and work locally.

# Clone Wiki

1. Click on [[Wiki|https://github.com/wicketstuff/core/wiki]]
2. Click on [[Git Access | https://github.com/wicketstuff/core/wiki/_access]]
3. Copy **writable** git location.
4. Clone the location like `git clone git@github.com:wicketstuff/core.wiki.git`

# Wiki Structure


`/Home.md` This is the home page that appears when users click on the wiki link for [[github.com/wicketstuff/core]].
`/dev` This is the directory for topics related to wicketstuff/core development like releases and this document.
`/projects` This is a directory for project pages.

Image resources can also be placed into any location in the directory structure.  I would recommend an `images` directory at each level in the heirarchy to keep things seperated.

They can then be referred to using an absolute name like 
```text
[[/path/to/image.png]]
```

Example:  Look at the [[https://github.com/wicketstuff/core/wiki/Wicket-Stuff-Core-Release-Process]] page (/dev/Wicket-Stuff-Core-Release-Process.md in the wiki git repository).


