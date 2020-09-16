This is currently just a link to various hackmd drafts indicating the current status of documentation edits and a couple of experiments.

If we're going to go with markdown as the ongoing format for this 'friendly fork' of the darktable documentation, we need to decide/agree some things.

### How are we going to host this online (assuming Hugo/goldmark?) and what markdown extensions are supported. It would be useful to spin up a PoC website with some dummy content so we can get some idea of structure.
 hugo site is here: https://paperdigits.github.io/dtdocs/

### How will the overall structure/layout (ToC and Physical file structure) be defined?

Do we need something that'll do nested sections from separate files? In that case we can process with the dita open toolkit, which is a little more complexity than I wanted, but has a good amount of flexibility and can produce both PDF and ePub. The "map" of the content looks like this: 
```
# Remote Lighting Network
   - [Introduction](introduction.md)
   - [Alternative lighting setups](alternatives.md)
       - [Low power installation](low-power.md)
       - [High power installation](high-power.md)
```
### How do we link between sections? (we need to try to keep links to an absolute minimum to reduce future maintenance)

We can use a relative path link in markdown: `[Link text](link.md)`

### We need to agree some standards for creating screenshots (1080p screen with clean config directory seems reasonable) and agree to only include images where absolutely necessary (similarly, to reduce maintenance).

Yes, that sounds good. We should also no include the WM chrome, so the screenshots look OS agnostic

[matt-maguire] Should also agree on which theme to use in screenshots (eg. "darktable" default, or "darktable-elegant-grey").

### We need to retain the ability to generate ebooks of the manual (preferably epub and pdf as a minimum) and agree how to do this (pandoc, presumably), ensuring it is compatible with the above decisions (structure, links and images are included correctly)

the dita open toolkit can produce both PDF and ePub. You can see about using docker to build here: https://www.dita-ot.org/dev/topics/creating-docker-images.html

Alternatively we can use pandoc, though pandoc does not allow us to give hierarchy to the markdown files.

### We need to decide how the pages will be translated

I'd vote that we use something like [Weblate](https://weblate.org/en/). We can spin up our own instance, or have a community instance that is sponsored by pixls, I'm sure.

### We need to agree how we're going to tag/index stuff

We should keep our markdown files small and on-topic, then use the markdown yaml header to tag things. We need a basic tagging vocabulary, but the amount that the current docs are indexed is overkill. Also the HTML website will have full text search (which isn't quite working yet in the current demo).