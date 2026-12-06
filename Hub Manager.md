---
title: Hub Manager Obsidian plugin
type: do
source: hosted
visibility: public
publish: false
hub_tags:
  - myhub
  - obsidian
description: v2
slug: hub-manager-obsidian-plugin
coverImage: content-pipeline-localfirst-all.png
version: 2
---
# Hub Manager: drawing the line AI won't cross

**Another plugin is coming for my content pipeline. But not for all of it.** 

As set out in [[MyHub on the ATmosphere]], while [[ReadingQ Manager]] gets content into my library (and from there into my [[Building a Karpathy LLMwiki inside my content pipeline|Karpathy LLMwiki]]) and adds a task to read it onto various reading queues, "Hub Manager" then takes over, supporting the rest of the content pipeline until content is ready to publish on my Hub. It's [live on Github](https://github.com/mathewlowry/hub-manager).

*(Notes: This is version 2 of this post. Version control in the footer.)*

![[pipeline-hubmanager-2.png]]

*The Hub Manager plugin takes over where [[ReadingQ Manager]] stops, helping create and move content through my pipeline until it's ready to publish onto my Personal Data Server (PDS) (image adapted from [[MyHub on the ATmosphere]])*.

## Managing knowledge in my library

As the above figure shows, Hub Manager provides a lot of different features, but they're all focused on managing markdown files and their metadata (known in Obsidian as frontmatter). For example:


![[hub manager - new hosted item.png]]

*The dialog called up by New hosted item as I created [[Building a Karpathy LLMwiki inside my content pipeline]].*

The above screenshot gives a glimpse of the entire content pipeline as managed with Obsidian, which includes the following frontmatter fields:

* By default, Hub Manager assumes 
	* this content will eventually be public (so **visibility = public**)...
	* ... but shouldn't be pushed to the PDS just yet (so **publish = No**). 
	* both defaults can easily be changed as I edit the content. 
* **Type** corresponds to the three types of content on [my Hub](https://myhub.ai/@mathewlowry/). If it's empty the content will become part of my wiki, which will move from its separate subdomain into a layer of content integrated underneath the Hub)
* The **slug** (the address the content will have on my Hub if/when published) is auto-generated from the title
* As it's a new file, **version = 1**. This can only changed by another feature (Create New Version, first imagined [in early 2023](https://mathewlowry.medium.com/two-wiki-authors-and-a-blogger-walk-into-a-bar-7106c8376c6e)), which is only available on content which has already been published (ie has a date in **published_at**). 
* I chose the **tags** from a dropdown which currently reads from an export of the tags on my Hub - when I finish integrating this workflow into my Hub's publication process, that taxonomy will be managed in the opposite direction: from my library, pushed to the Hub.

## Publication step

When I wrote [[Hub Manager - 1 - 2026-12-06|the previous version of this file]] I thought publishing knowledge in my Library would be done separately, by a fork of SootyOwl's (aka [@tyto.cc](https://bsky.app/profile/tyto.cc)) [obsidian-standard-site](https://github.com/SootyOwl/obsidian-standard-site) plugin. 

When Loki and I started work on this in early December, however, Loki recommended *incorporating* a modified version of SootyOwl's code into Hub Manager. While the original code provided the connection to the PDS, the Markdown conversion and the record builder, Loki worked on three features to add to my pipeline:

* Publish hosted item: gives you a preview of the title, address, publication, tags, and cover image and a big 'ole publish button
* Unpublish hosted item, with a check - you need to type the title in full to confirm
* Choose standard.site publication, so you can publish content to different publications if you really want to.

Tweaks include:

* auto-creating a small version of oversized cover images for publication
* in testing, SootyOwl's "Sync all" command published content from outside the publication folder, so I removed the command entirely for now. By limiting publication to content in one Obsidian folder, my Hub can be part of my wider private library, but I'll be publishing one item at a time until this is more mature
* publishing inline links as links only if the target can itself be published - this allows my internal notes to link to each other without accidentally publishing an internal-only file, although for now the existence of that file *is* published. I'll definitely be building on this for Spaces, where some files will be "Subscriber only" (public, but not for everyone).

**Next:** However, it only handles my Hub's standard.site content for now, and so needs further development to manage the publication of Hub content based on the Semble.so lexicon, along with the myhub sidecar (see [[MyHub lexicon strategy]]). I decided to not wait for that before publishing this, so I can let SootyOwl know how I'm building on their code. My code remains a personal project, created and shared to serve as a proof of concept, however, so I'm not committing to maintaining anything (see [[ReadingQ Manager]]: On Vibe Coding).

## Drawing a line

Both plugins were vibe-coded by Loki, which also manages the [[Building a Karpathy LLMwiki inside my content pipeline|LLM wiki]] sitting inside my Private Library. But while these tools all *support* the processes of curating other people's content, creating my own, and publishing everything onto my Hub, **the actual writing cannot be performed by AI, because writing = thinking**. 

> writing = thinking

Not that Loki can't write - it can, badly, but like all LLMs it's improving. But the process of writing is indispensable to both learning other people's ideas and coming up with your own. If you rely on an AI to write your notes, posts and articles for you, none of that knowledge will actually get into your head, where it can connect to everything else there to spark new ideas. As the authors of [a recent MIT report](https://aiandeducation.mit.edu/report/) put it, "Getting the right answer from a chatbot can create the illusion of learning".

So while Loki may help me organise, it's still me who identifies what's valuable and why, and writes every word. Otherwise I'll internalise, and publish, nothing of value.

---
## Revision Notes

This is one of this wiki's pages managed with the **permanent versions pattern** described in  [Two wiki authors and a blogger walk into a bar…](https://mathewlowry.medium.com/two-wiki-authors-and-a-blogger-walk-into-a-bar-7106c8376c6e)  

- changes in this version (2026-12-06): 
	- tweaked intro image
	- new section "Publication step": publishing is now part of Hub Manager, built on SootyOwl's obsidian-standard-site code, instead of a separate fork
- version control
    - this is version: 2
    - this is the current version: [[Hub Manager]]
    - here is the previous version: [[Hub Manager - 1 - 2026-12-06]]