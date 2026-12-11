---
title: MyHub lexicon strategy
type: do
source: hosted
visibility: public
publish: false
hub_tags:
  - myhub
  - atprotocol lexicon
  - standard.site
  - semble
  - credible exit
description: v1
slug: myhub-lexicon-strategy
coverImage:
version: 1
---

# MyHub lexicon strategy

**For a Hub to appear on the Atmosphere, it must be published using an ATprotocol Lexicon. But do I need a dedicated MyHub Lexicon, or can I build on what's already there?**

_(Note: This is version 3 of this post, published to get the input of people who know 1000x more about ATprotocol lexicons than I do. Version control details in the footer.)_

Getting content published onto the Atmosphere means publishing it in certain formats known as lexicons - as [Lexicon Garden](https://lexicon.garden/) shows, there are plenty of them, and if you don't find the one you need you can create and share your own. 

On the content pipeline, therefore, the lexicon(s) I need for this project are an integral part of the final step, when content reaches the user's PDS.

![[pipeline-lexicons.png]]

*Image adapted from [[MyHub on the ATmosphere]].*

So what should MyHub's lexicon strategy be?

## Working principles

Apart from supporting a relaunched Hub, I want the basic "reading/thinking/writing/publishing stack" I'm developing to support many more sorts of site. This helps drive a few general principles for any MyHub lexicon:

- **Reproduce:** my focus is on replicating what I have today on [my Hub](https://myhub.ai/@mathewlowry/), but I also want to be...
- **Flexible:** create a general foundation which can be adapted by anyone to build any personal or community site, not just Hubs; 
- **Minimise:** I prefer to use existing lexicons where possible. If I must adapt them, I prefer to add a sidecar before extending or forking the lexicons myself.
- **Credible exit:** the lexicon should focus on the **data** required for credible exit, with  features required to display that data left to the **presentation app** (in my case, the myhub.ai platform). That way users can launch a hub on myhub.ai, but then leave to build their own without losing any data.

## Two Lexicons and a Sidecar

**My current strategy is not to build a full MyHub lexicon: instead, I aim to use [standard.site](https://standard.site/) and [Semble](https://semble.so/), with one general sidecar for the features needed for Hubs.** 

This should allow me to rebuild MyHub.ai "as is" ("Reproduce" principle), while ensuring others can create different sorts of site using the same underlying structure - my first upgrade, for example, is to integrate my wiki (currently on https://experiments.myhub.ai, where you're probably reading this) into my Hub.

### Interoperability

**The key benefit of using existing lexicons wherever possible is to maximise interoperability.**

Interoperability is every Atmosphere app's (potential) killer feature, and ensures that Hubs sit alongside other forms of collective intelligence (blogs, semble collections, etc.) and interoperate with them.

This is critical to collective intelligence, allowing different people to consume and organise the same underlying data using different tools, in the process building networks of people interested in the same topics, and allowing those networks to exchange data *across* those different tools. 

This also allows for enormous and dynamic creativity in the design and development of the tools themselves, as each can work with all the data from the day they launch.

#### How a Hub is built

To understand this you need to understand how a Hub will be built on the Atmosphere:

* You prepare content, either on a (to be rebuilt) MyHub.ai or, if you're using the local path, on your hard drive, using tools like my [[ReadingQ Manager]] and  [[Hub Manager]] Obsidian plugins
* When content is ready you publish it to your PDS, where it is stored in records built according to the rules of the standard.site and Semble lexicons, with additional data stored in an extra record following the MyHub sidecar schema (the details are set out in [[#Content breakdown in full]], below)
* a content management system (rebuilt MyHub.ai or one you cook up yourself) reads the content from your PDS and presents it on your site.

#### Your content on multiple apps

That sounds like any content management system, but because we're building this using lexicons already used by other apps, those apps can also read your content - ie, users can consume your content via the app of their choice. For example:

* my curated Hub items appear automatically on my Semble account, as curated Hub items *are* Semble items
* my hosted items, as well as wiki pages and Overviews (see below), can be read using any standard.site reader because they *are* standard.site pages, and my Hub is a standard.site Publication
* hosted items, wiki pages and Overviews also get Semble cards created for them. Each link in their Bodies becomes a Semble connection from that card to the linked URL. So my longform appears in Semble alongside my curated items, and anyone holding a card for something I link to can follow the trail back to my piece. 

**Users of these apps can therefore subscribe to, interact with and consume this content on their app of choice, without visiting my Hub.** People I may never meet can add my content to their Semble library, while others can subscribe to and read the longform content in their standard.site app of choice, and even keep up to date as I create new major versions of individual Overviews or wiki pages.

While the extra data that provide Hub users additional features (e.g, filter content by Type and tag) are stored in the associated sidecar, I do publish some of that content into these apps - for example:

* while standard.site has a `tags` field, Semble cards don't. However Semble does recognise hashtags within the card's Note. While each curated Hub item's tags are stored in the sidecar, they're therefore also added to the Semble Note as hashtags. I also do this for the Semble cards created for each standard.site record
* while my curation notes are published in full HTML on my Hub, Semble's Note is plaintext. I therefore store my Body in the sidecar, and publish a plaintext version onto the Semble Note, trimmed to fit between an automated preface ("An HTML version of this content can be found at: URL") and the hashtags

#### Hub Overviews and Semble Collections

**The really interesting feature, however, is the Hub Overview content type.** 

On MyHub.ai, Overviews combine a full HTML Body and a tag bundle search result. The Body is your summary and synthesis of a set of Hub Items which updates itself - i.e., if a Hub item has a tag included in an Overview's tag bundle, it appears in that Overview. Hub items can therefore appear in multiple Overviews ([more](https://myhub.ai/items/faq-whats-a-zettelkasten-overview)).

While Semble has Collections, they are very different: there is no rule-based system for adding a Semble card to a Semble Collection (each card is added manually to a Collection), and they have a very short (500 character) plaintext description.

**So a full MyHub Overview combines the two lexicons and the sidecar:**

* a standard.site article, containing an automatic link to the tag bundle's search results on the Hub, for users consuming the content via their standard.site reader
* the Overview's tag bundle is stored on the sidecar, so users wishing to migrate away from MyHub can take everything with them
* the Overview also gets a Semble card *and* a Semble Collection. Both are created when the Overview is created, and both are updated automatically - eg every time a new Hub item appears on my PDS with a tag that appears in an Overview's tag bundle, its Semble card is added to the corresponding Semble Collection 
* The Semble Collection's description, finally, opens with a link to the full overview on the Hub, followed by the start of the Overview, cut to fit, in plain text.

(there can also be body-less Overviews, but explaining the difference really complicates the text so I'll tackle that in v4).
### The sidecar

As far as I understand it, the sidecar is a separate record that points at the document or card, with the same record key where possible. It should be as general as possible (Flexible principle), so:

* rather than encoding MyHub's Like/Think/Do as a vocabulary, the sidecar simply provides the possibility for having a vocabulary - if you use Like/Think/Do, then MyHub.ai's default natural navigation phrase can work with your data; if you cook up a different one, you'll need a different phrase, or build your own app 
* similarly, where MyHub.ai has a quality scale of "Normal/Best", someone else should be able to use another quality scale.

I currently see the following Fields:

- `subject`: the record it describes
- `classification`: `{vocabulary, value}`, e.g. MyHub Types / think
- `rating`: `{scale, value}`
- `tags`: curated items only (standard.site documents have their own `tags`; Semble cards don't)
- `versions`: `{number, permanent, previous, current}`, the permanent-versions pattern
- `legacy`: old `/items/<slug>` addresses and Overview numbers
- `source`: hosted or curated
- `selection`: an Overview's tag bundle (tags combined with OR)
- `body`: in Markdown (the Semble NOTE gets a plain-text copy). This is for curated items only, as hosted items, Wiki pages and Overviews (with a Body) have a standard.site `content` field (for which we'll use Markdown) and a plain-text copy
- `images`: for any item with inline images, uploaded to the PDS, this lists them. Note:
	- this allows us to use simple Markdown format for the standard.site `content` field, which is used for the body in hosted items, wiki pages and Overviews, making credible exit a little easier
	- main images need nothing from the sidecar: standard.site has a coverImage field, while curated cards have Semble's imageUrl. Both are chosen by the user via the Obsidian [[Hub Manager]] plugin.


### Content breakdown in full

The above results in the following use of lexicons and sidecar for the various sorts of content found on MyHub:

| Content                 | Base record                                                                                                                                                            | Sidecar adds                                                                                  | Other apps see it as                                                                                                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Hosted Hub item         | `site.standard.document` (its own `tags` holds hub tags), plus a Semble URL card for the item's own page                                                               | type, rating, version links, old address                                                      | a standard.site article, and a Semble card                                                                                                 |
| Wiki page               | `site.standard.document`, plus a Semble URL card for the page                                                                                                          | version links, old address; no type                                                           | a standard.site article, and a Semble card                                                                                                 |
| Curated Hub item        | Semble URL card (`network.cosmik.card`); <br>the associated NOTE card holds a plaintext version of the Hub item's Body                                                 | type, rating, tags, old address, Hub Body (markdown), pointing to any inline images (v. rare) | a Semble card, with a plaintext version autocreated from the Hub content (max. 10k bytes in the lexicon; Semble's app may limit it to 500) |
| Overview with a body    | `site.standard.document`, plus a Semble URL card for the Overview's page, plus a Semble collection (`network.cosmik.collection`) of every item matching its tag bundle | tag bundle, old Overview number (and so old address)                                          | a standard.site article (includes a link to the tag bundle's search results), a Semble card, and a Semble collection                       |
| Overview without a body | a Semble collection (`network.cosmik.collection`) of every item matching its tag bundle                                                                                | tag bundle, old number                                                                        | a Semble collection                                                                                                                        |
| The hub                 | `site.standard.publication`                                                                                                                                            | menu and its order, wiki sidebar sections                                                     | a standard.site publication                                                                                                                |
| Permanent version links | `network.cosmik.connection` but with  type = "supersedes"                                                                                                              |                                                                                               | Semble will show this connection type as   *Related*, until it supports "supersedes"                                                       |
| Links in longform       | `network.cosmik.connection`, type REFERENCES, from the page's Semble card to each URL it links to                                                                      |                                                                                               | Semble connections                                                                                                                         |

A few background notes:

* Hub item/Wiki page: Hub items are published on [my Hub ](https://myhub.ai/@mathewlowry/)(which is collapsing), while you're looking at a wiki page currently published on my wiki subdomain using a local-first approach (Obsidian + GitHub via [Massive.wiki](https://github.com/Massive-Wiki/massive-wiki-publishing-kit)). The [[MyHub on the ATmosphere]] project will combine the Hub and the wiki into one site, and allow for both local-first and platform-based publishing. All I'll need to do to "promote" one of my wiki pages to my Hub is add a Type (below)
* Hosted/Curated: Hub items are either hosted in full on the Hub, or they're curating content published somewhere else, in which case they add value through their Body text. All use the same set of tags 
* Type: all Hub items are either Things I Like (ie, social bookmarks), Think (blog posts) or Do (professional references). Other types of site may not have types at all, or different ones   
* Type, Overviews, tags and other taxonomies combine to provide a Hub with a natural language navigation phrase - see [How does my hub's search and browse work](https://myhub.ai/items/19-faq-how-does-my-hubs-search-and-browse-work).
* Permanent version: currently used in my experimental wiki (check it out in the footer) but could also be useful for any longform content on the Hub (Overviews, Hosted items)
* "old address" is just to manage the migration of the existing Hubs to their new environment.

## Next questions, next steps

This is clearly unlikely to be the last version of this page. Once the following questions are answered, however, I can build this into my vault, and then upgrade [[Hub Manager]] so that it handles the rest of the MyHub content.

### Existing lexicons

There are a couple of issues I need to figure out with Semble:

* while I love the idea that the content created in my private vault is published onto a Hub in a form other apps like Semble can use, it does mean that I could edit it in Semble.so. That would change the content of my Hub *without* those changes getting back into my personal vault. I'll need something to mitigate this, as a published item still has an important role in my vault: I can create a new version as my thinking changes, for example, while the text remains an integral part of my [[Building a Karpathy LLMwiki inside my content pipeline|Karpathy wiki]] and is extremely useful to the personal AI agent in there. 
* at some point I'm going to need to backfill and publish: take the entirety of my existing Hub and wiki into Obsidian, process it into this lexicon strategy, and publish the lot (~4500 items, each creating multiple records) to my PDS. To not flood Semble I *hope* that writing each card with its original date will help. Hosted items, wiki pages and Overviews, however, each create a Semble Connection with each link in their bodies, and each Connection then notifies the people holding the card it points at. I think I'll need some kind of quiet import.

And one issue re: standard.site: do permanent versions (ie, not the latest version of a versioned longform piece - see footer) need to be hidden from standard.site users? 

### Looking further ahead

My keep-it-simple "Reproduce" principle is why this entire project is pre-Spaces, so drafts currently stay in the vault. 

For the same reason I haven't yet considered other apps and lexicons, nor Chris Shank's [A lexicon proposal for user-defined collections](https://blog.chrisshank.me/3myvawharjk2g) in full. At first glance `community.lexicon.collections` doesn't add more value to MyHub Overviews than Semble Collections (which, obviously, have a lot more users), but we could add it if it became useful. 

Similarly, while the `itemData` record type cannot replace the MyHub sidecar, it can provide a sort of wrapper which might be useful later. So in the details of the MyHub sidecar, we'll define the item fields as a separate, named object within it. It's only a proposal now, but if `itemData` does settle down and apps start reading it, the same object can go in its metadata slot without a redesign.

I also need to look at the rating format proposed by Tynan Purdy in [Rating all the things](https://tynanpurdy.com/site.standard.document/3mvtpya6zku23/).

And by the time I've done that, there'll almost certainly be more to consider.

---
## Revision Notes

This is one of this wiki's pages managed with the **permanent versions pattern** described in  [Two wiki authors and a blogger walk into a bar…](https://mathewlowry.medium.com/two-wiki-authors-and-a-blogger-walk-into-a-bar-7106c8376c6e)  

- changes in this version (2026-12-11): 
	- added a ton of detail and updates 
- version control
    - this is version: 3
    - this is the current version: [[MyHub lexicon strategy]]
    - here is the previous version: [[MyHub lexicon strategy 2]]