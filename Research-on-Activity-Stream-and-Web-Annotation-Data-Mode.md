# Activity Streams
Activity Streams is a standard prepared for expressing human behaviors or actions in an easily understandable JSON format. This standard show a simple way to illustrate the ordinary day actions.
[Source](https://www.w3.org/TR/activitystreams-core/)

## Basic Example
Mustafa recorded a new video on “financila inclusion".  This sentence would be represented as follows;
* Actor: Mustafa Yıldız
* Verb: Record
* Object: Financial Inclusion
* Target: New Video

## Minimal Activity
`{`
  `"@context": " https://www.tradingview.com/widget/ticker/",`
  `"summary": "Mustafa added a new ticker",`
  `"type": "Add",`
  `"actor": "Mustafa",`
  `"object": <span class="tv-ticker-item-change__change js-symbol-change">49.00</span> "`
`}`
## Notable sites with activity streams
* Facebook's News Feed
* Gnip
* Salesforce.com's Chatter
* Traction TeamPage Release 5.0 adds activity streams to Enterprise 2.0 social software platform[9]
* Twitter
* Tumblr
* Snapchat
* Spotify
* Pinterest

## Why is it Needed? 
Since the proliferation of activity streams on websites, there have been calls to standardize the format so that websites could interact with a stream provided by another website. The Activity Streams project, for example, is an effort to develop an activity stream protocol to syndicate activities across social web applications.

# Web Annotation Data Model
Describes the underlying Annotation Abstract Data Model as well as a JSON-LD serialization. This model is a standard or blueprint created to take and reuse similar annotations on the web. Web Annotation provides a standardized data model for Annotations to create, edit, and share standard words, content, protocols, models, and links.

## Why is it needed?
Readers write comments on what the authors write. However, before the web annotation, the following problems arise.
* Content publishers can modify or delete reader comments.
* Content publishers may not allow comments.
* Important comments can be at the bottom, irrelevant comments at the top.
* It is not possible for readers to save their comments and move them to another platform.

## Usage Cases
With the W3C model, these problems have been solved and standards have been developed. Web annotation is used for the following purposes.
## Adding and monitoring 3rd party comments
## Information sharing and filtering
## Semantic tagging of content
## Enriched search
## Identification of common areas of interest
## Content enrichment
## can help in building an ecosystem for fact checking in order to prevent fake news.
The most prominent usage area is online collaboration. Some examples are as follows.
* **Kami**: Kami provide users with the essential tools to create an engaging and collaborative learning environment. Students can annotate on eBooks, publisher-supplied PDFs, worksheets and more. Students can easily complete tasks and save files with Kami’s Learning Management Systems integration. Teachers can markup, discuss and provide feedback using Kami’s text, audio, and video annotation tools. These collaborative tools encourage active, real-time participation in the classroom. [Source](https://www.kamiapp.com/)

* **Genius**: Genius is the ultimate source of music knowledge, created by scholars/members from around the world, who share facts and insight about the songs and artists they love. Members get their own profile page and the ability to follow other scholars and artists. Once you have an account, you can start adding knowledge and earning Genius IQ (the points you earn by adding knowledge, Every scholar has a total IQ number next to their name that represents how knowledgeable they are.) Members can post content, add annotations, make a suggestion or propose an edit, ask or answer a question with Q&A. Community can review annotations & edits, upvotes & pyongs, follow people, create forums, direct message any user, and publish community rules. Also platform assigned different roles to the content writers according to their contribution. [Source](https://genius.com/Genius-how-genius-works-annotated)

* **Mendeley**: Mendeley provides research management system that includes annotations.[Source](https://www.mendeley.com/)

* **Google Sidewiki:** Although it was implemented as the most comprehensive web annotation application, it was closed in 2011 due to some criticism.
