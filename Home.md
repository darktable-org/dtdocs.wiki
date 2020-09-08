This is currently just a link to various hackmd drafts indicating the current status of documentation edits and a couple of experiments.

If we're going to go with markdown as the ongoing format for this 'friendly fork' of the darktable documentation, we need to decide/agree some things.

* How are we going to host this online (assuming Hugo/goldmark?) and what markdown extensions are supported. It would be useful to spin up a PoC website with some dummy content so we can get some idea of structure.
  > hugo site is here: https://paperdigits.github.io/dtdocs/
* How will the overall structure/layout (ToC and Physical file structure) be defined?
   > Do we need something that'll do nested sections from separate files? In that case we can process with the dita open toolkit, which is a little more complexity than I wanted, but has a good amount of flexibility and can produce both PDF and ePub. The "map" of the content looks like this: 
```
# Remote Lighting Network
   - [Introduction](introduction.md)
   - [Alternative lighting setups](alternatives.md)
       - [Low power installation](low-power.md)
       - [High power installation](high-power.md)
```
* How do we link between sections? (we need to try to keep links to an absolute minimum to reduce future maintenance)
* We need to agree some standards for creating screenshots (1080p screen with clean config directory seems reasonable) and agree to only include images where absolutely necessary (similarly, to reduce maintenance).
* We need to retain the ability to generate ebooks of the manual (preferably epub and pdf as a minimum) and agree how to do this (pandoc, presumably), ensuring it is compatible with the above decisions (structure, links and images are included correctly)
* We need to decide how the pages will be translated
* We need to agree how we're going to tag/index stuff