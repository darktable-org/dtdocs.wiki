A ToDo list of the remaining work for the project. Feel free to add/edit items. 

Please indicate that you want to take ownership of something before working on it, to try and avoid conflicts.

# General

A few non-content-related things:

- [ ] Finish writing the manifesto/announcement email (https://hackmd.io/kYPaRFX6QFa6_18oN_lQTg)
- [X] PDF creation guide (@paperdigits)
- [ ] ePub creation (@paperdigits)
- [ ] Translation workflow - We'll use Weblate: https://weblate.pixls.us @paperdigits needs to figure out exactly how it works.

# Style and Layout

- [ ] Some options for displaying images (2, 3, 4 in a row; full width; half width; icon)
- [ ] Make fixed-width font stand out a bit more. Currently it can be hard to distinguish between fixed-width and normal characters.
- [x] Slightly larger gap between paragraphs
- [ ] Section numbering
- [X] reduced header font sizes
- [ ] Make the side panel and content panel scroll independently (so that the side panel doesn't reset position when you click on a link). Even better would be for the side panel to always show the current content page and scroll to the new page if you click on a link. (I don't want much)
- [x] Previous/Next buttons on website to navigate content
- [X] Definition Lists: Perhaps a bit more space between definitions and a smaller indent (on the pdf anyway). I've tried using them for keyboard shortcuts but it doesn't really look right with a single letter (for the shortcut) followed by that big an indent.
- [ ] Where a module control has multiple options, each with a description, we need to agree the best way to present this, as there are a couple of ways it's being done at the moment, none of which are ideal. We should assume that the name of the control will be followed by one or more paragraphs of definition, followed by a paragraph for each of its options.
- [ ] Agree a consistent way to show keyboard and mouse shortcuts both inline and as a block. I would suggest that keyboard keys should be fixed-width but mouse actions (click, right-click, scroll) should not. This might take a bit of work to make consistent.
- [ ] Previous/Next buttons don't work at the start/end of a directory of files is reached
- [ ] How about a mid-grey background?! Would make the grey-on-black icons easier to see

# Content

At the end of this we'll need a few reviews:

- [ ] Where are images required?
- [ ] Copy edit: is this still in English
- [ ] Tech edit: does this still reflect how darktable works

Sections from the current user manual that are missing

- [ ] 2.1.4 Full Preview
- [ ] 2.3.6 Lua Scripts Installer
- [ ] Lua API manual is currently built separately - should that be out of scope here (for now)?

Sections to write/finish:

- [ ] Add images (only where absolutely necessary)
- [ ] `darkroom/interacting-with-modules/search-and-group` Module groups and search (OMG [#5683](https://github.com/darktable-org/darktable/pull/5683) is merged - guess we'd better start documenting it)
- [ ] `module-reference/processing-modules/contrast-equalizer` **(@matt-maguire WIP)**
- [ ] `module-reference/processing-modules/negadoctor` (see the [darktable 3.2 blog post](https://www.darktable.org/2020/08/darktable-3-2/))
- [ ] `module-reference/processing-modules/retouch` (see the [darktable 2.6 blog post](https://www.darktable.org/2018/12/darktable-26/))
- [ ] `module-reference/utility-modules/darkroom/module-groups` (OMG [#5683](https://github.com/darktable-org/darktable/pull/5683) is merged - guess we'd better start documenting it)
- [ ] `module-reference/utility-modules/lighttable/lua-scripts-installer`
- [ ] `lighttable/lighttable-modes/zoomable-lighttable` Needs more details about how it works - this section is virtually empty at the moment. [@matt-maguire not sure there is a lot to be said for this feature -- if you have a lot of photos in your collection, you can zoom out with mouse wheel, drag the view around until you see what you are looking for in the thumbnails, then zoom back in. Doesn't seem too useful unless you have already cached the thumbnails, otherwise it takes a long time to draw them, at least for my 61MP camera. Maybe can mention something about the darktable-generate-cache cli tool?]
- [ ] `module-reference/utility-modules/shared/focus-peaking` (some info in [#3716](https://github.com/darktable-org/darktable/pull/3716))
- [ ] `module-reference/utility-modules/darkroom/color-assessment1` (some info in [#3736](https://github.com/darktable-org/darktable/pull/3736))
- [ ] `guides-and-tutorials`