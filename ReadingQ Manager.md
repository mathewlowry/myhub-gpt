---
creation date: 2026-08-24 11:34
modification date: 236 August 2026 11:34:51
---
# ReadingQ: building my first Obsidian plugin with Claude Code


**The Reading Queue Manager Obsidian plugin is a first step towards creating an entirely local-first content pipeline to feed my Hub, *and* publishing it onto the Atmosphere. It's also the first time in 15 years I've gotten something useful from AI.**

*(Notes: This is version 5 of this post - more details in the footer.)*

## Context

I've been organizing my reading-thinking-writing-publishing-sharing process using a [content pipeline](https://medium.com/the-mission/why-you-need-a-personal-content-strategy-ff05c84fccfd) for well [over 10 years](https://medium.com/better-humans/manage-the-firehose-or-it-will-manage-you-791097bc53e2). I've barely tweaked it since 2013: 

* resources (potentially interesting things to read) still arrive in curated inboxes, 
* which I scan to select content for my Reading Queue; 
* then they're read, annotated, tagged and published onto my Hub as [Stuff I Like](https://myhub.ai/@mathewlowry/?quality=all&types=like&timeframe=anytime), 
* with most also informing the [Stuff I Think or Do](https://myhub.ai/@mathewlowry/?quality=all&types=do&types=think&timeframe=anytime) precisely *because* I spent that time annotating them, rather than just speedreading. 

The *tools* I use to move and develop knowledge through that pipeline, however, have evolved many times: Pocket & Raindrop (reading queues); delicious & diigo (personal libraries); ifttt, Tumblr, *Obsidian, MassiveWiki, MyHub, LinkedIn, Medium & Leaflet* (publishing systems); and Twitter, Facebook, *LinkedIn, Leaflet & Bluesky* (social distribution) have all played their part. Those in italics still do.

As set out in [[MyHub on the ATmosphere]], I'm now rebuilding the entire content pipeline to be local-first: interesting resources are pulled into files managed locally on my PCs (they're synched, obviously), where they become part of my private library, which is where I write content to be published to the outside world via my Personal Data Server. 

![[pipeline-plugins-rqm-5.png]]
*Image adapted from [[MyHub on the ATmosphere]].*

## Why this plugin? 

Whatever the tool, one link in my pipeline has always been the weakest: getting from *adding* something to my Reading Queue to actually *reading and annotating* it. This is not a tool problem, as an article I just dug up from my Reading Queue points out:

> "*a bookmark is a promise you make to a version of yourself who never shows up... capturing gives you the exact dopamine hit that thinking is supposed to give you, minus the work*" - [The Rise and Fall of the Second Brain](https://medium.com/health-science/the-rise-and-fall-of-the-second-brain-30d164b56750), Chris Ng, 6 August 2026.

A few weeks ago I would never have been able to find that article - my Reading Queue was a Raindrop account, so the only pipeline content I could actually find was the stuff I'd already read, annotated and tagged. 
## How ReadingQ Manager now works

**But I saw Chris' article just after I set up my plugin, so I shared it to my Obsidian vault, not Raindrop.** 

Here's what that looks like with [v2 of the ReadingQ Manager  plugin](https://github.com/mathewlowry/reading-queue-plugin):

* I was using a mobile phone, where "Share to Obsidian" allows me to append the URL to the bottom of my vault's daily note. I designed my daily note using [Templater](https://community.obsidian.md/plugins/templater-obsidian), so Chris' URL appeared under the last heading ("*shared from apps*") 
	* (note: if I had been using a browser, I've configured [Obsidian Web Clipper](https://obsidian.md/clipper) to do the same thing with a keystroke)
* sometime later that day my plug-in was activated, either by me opening Obsidian on either of my PCs, or triggering it manually from my phone
* it sent a chunk of Chris' article to Claude, which compares it to my project list (a semantically rich file in my Obsidian vault) and returns one or more **project tags**. The above article, for example, was tagged #productivity, which helped me find it for this post before I actually processed it fully
	* (note: if no project can be found, it returns #tagme)
* (NEW in v2) it then **clips the article itself into a note of its own** in my reading queue folder, using [Defuddle](https://github.com/kepano/defuddle) (the engine inside Obsidian Web Clipper) to grab the full text and convert it into markdown, under frontmatter recording the title, the original URL, the author, the site and the tags (this is the main upgrade since [[ReadingQ Manager - 2 - 2026-09-05|v2 of this post]], and is required so because I'm  [[Building a Karpathy LLMwiki inside my content pipeline]])
* finally, it processes the line containing the URL in my daily note:
	* the line becomes a [Task](https://community.obsidian.md/plugins/obsidian-tasks-plugin) pointing at that new note and the original URL; 
	* the task also gets a deadline of tomorrow, the project tag(s) and the #readme tag; 
	* and it's moved up to the penultimate section of my daily note ("Added to readme today"), so the inbox empties itself and nothing is ever processed twice.

**As a result, the raw content of the article is now sitting in my vault, while the Tasks plugin ensures that the ToDo to read and (if useful) push it down my content pipeline appears:**

* in today's daily note (under "Added to readme today") and **tomorrow's daily note** (under "to read today") thanks to the auto-added deadline and my daily note template 
* in each **relevant project's ToDo list** (a section of each project's Map of Content), thanks to the auto-added project tag.
* in a **central Reading Queue**, where it can be easily filtered by tag (that's how I found Chris' article)

Note that **ReadingQ Manager is not a panacea:** it doesn't solve the underlying challenge of finding the time to read and annotate content on my Queue, as that's where I actually learn and generate many of my ideas. 

But it's still an improvement: 

* **reading queue content now appears everywhere relevant** throughout my notes, and I am more likely to find time to read it if I've saved time to discover it, when I need it. 
* I can ask Loki to automatically organise a wiki around that content, and then use that as a knowledgebase (see [[Building a Karpathy LLMwiki inside my content pipeline]]) and the *visualise* it (see [[Visualising my Karpathy wiki]]).

---

## Revision Notes

This is one of this wiki's pages managed with the **permanent versions pattern** described in  [Two wiki authors and a blogger walk into a bar…](https://mathewlowry.medium.com/two-wiki-authors-and-a-blogger-walk-into-a-bar-7106c8376c6e)  

- changes in this version: (2026-10-04):
	- tweaked image
	- moved last section into new file: [[On vibe coding MyHub onto the Atmosphere]]
- version control
    - this is version: 5
    - this is the current version: [[ReadingQ Manager]]
    - here is the previous version: [[ReadingQ Manager - 4 - 2026-12-06]]