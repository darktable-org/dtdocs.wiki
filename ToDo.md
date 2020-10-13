A ToDo list of the remaining work for the project. Feel free to add/edit items. 

Please indicate that you want to take ownership of something before working on it, to try and avoid conflicts.

# General

A few non-content-related things:

- [ ] Finish writing the manifesto/announcement email (https://hackmd.io/kYPaRFX6QFa6_18oN_lQTg)
- [ ] ePub creation (@paperdigits)
- [ ] Translation workflow - We'll use Weblate: https://weblate.pixls.us @paperdigits needs to figure out exactly how it works.

# Style and Layout

- [X] Some options for displaying images (2, 3, 4 in a row; full width; half width; icon)
- [ ] Make fixed-width font stand out a bit more. Currently it can be hard to distinguish between fixed-width and normal characters.
- [ ] Section numbering (@paperdigits notes: Things are numbered in the PDF, but I don't see this adding value to the HTML.)
- [X] Make the side panel and content panel scroll independently (so that the side panel doesn't reset position when you click on a link). Even better would be for the side panel to always show the current content page and scroll to the new page if you click on a link. (I don't want much)
- [ ] Where a module control has multiple options, each with a description, we need to agree the best way to present this, as there are a couple of ways it's being done at the moment, none of which are ideal. We should assume that the name of the control will be followed by one or more paragraphs of definition, followed by a paragraph for each of its options.
- [ ] Agree a consistent way to show keyboard and mouse shortcuts both inline and as a block. I would suggest that keyboard keys should be fixed-width but mouse actions (click, right-click, scroll) should not. This might take a bit of work to make consistent.
- [ ] Previous/Next buttons don't work at the start/end of a directory of files is reached
- [ ] Breadcrumbs at the top of page would be nice too
- [X] How about a mid-grey background?! Would make the grey-on-black icons easier to see

# Content

At the end of this we'll need a few reviews:

- [ ] Are there any more sections that would be better explained with images?
- [ ] Copy edit: is this still in English
- [ ] Tech edit: does this still reflect how darktable works

Sections from the current user manual that are missing

- [ ] 2.1.4 Full Preview
- [ ] Lua API manual is currently built separately - should that be out of scope here (for now)?

Sections to write/finish:

- [ ] `module-reference/utility-modules/darkroom/manage-module-layouts` **[#6489](https://github.com/darktable-org/darktable/pull/6489) is merged - need to update screenshot/preset descriptions**
- [ ] `guides-and-tutorials`

# Incorporate 3.4 Changes

- [ ] Go through the darktable closed PR list (3.4 milestone) and list all new features and 'official' usermanual changes, to ensure that all are incorporated into the current dtdocs site. At the same time, can also update the list in the 3.4 release article (and perhaps reuse some of our own content in it). **@elstoc has added new [ToDo 3.4](./ToDo-3.4) wiki page**