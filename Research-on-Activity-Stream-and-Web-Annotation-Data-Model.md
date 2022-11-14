# Activity Streams
Activity Streams is a standard prepared for expressing human behaviors or actions in an easily understandable JSON format. This standard show a simple way to illustrate the ordinary day actions.
[Source](https://www.w3.org/TR/activitystreams-core/)

## Basic Example
Mustafa recorded a new video on “financial inclusion".  This sentence would be represented as follows;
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
An annotation is a rooted directed graph that establishes relationships among  rosurces (etc. a Body or a Target). Content of the body are "about" the target. Users often want to select part of a resource and not the entire content. A Selector is used to extract the segment from a resource. For example, selectors are available to select some region of an image; an exact quote; content that matches a CSS or XPath rule; some text by its start and end positions; and so on.

## Why is it needed?
Readers write comments on what the authors write. However, before the web annotation, the following problems arise.
* Content publishers can modify or delete reader comments.
* Content publishers may not allow comments.
* Important comments can be at the bottom, irrelevant comments at the top.
* It is not possible for readers to save their comments and move them to another platform.

## Usage Cases
With the W3C model, these problems have been solved and standards have been developed. Web annotation is used for the following purposes.
* Adding and monitoring 3rd party comments
* Information sharing and filtering
* Semantic tagging of content
* Enriched search
* Identification of common areas of interest
* Content enrichment
* can help in building an ecosystem for fact checking in order to prevent fake news.

The most prominent usage area is online collaboration. Some examples are as follows.
* **Kami**: Kami provide users with the essential tools to create an engaging and collaborative learning environment. Students can annotate on eBooks, publisher-supplied PDFs, worksheets and more. Students can easily complete tasks and save files with Kami’s Learning Management Systems integration. Teachers can markup, discuss and provide feedback using Kami’s text, audio, and video annotation tools. These collaborative tools encourage active, real-time participation in the classroom. [Source](https://www.kamiapp.com/)

* **Genius**: Genius is the ultimate source of music knowledge, created by scholars/members from around the world, who share facts and insight about the songs and artists they love. Members get their own profile page and the ability to follow other scholars and artists. Once you have an account, you can start adding knowledge and earning Genius IQ (the points you earn by adding knowledge, Every scholar has a total IQ number next to their name that represents how knowledgeable they are.) Members can post content, add annotations, make a suggestion or propose an edit, ask or answer a question with Q&A. Community can review annotations & edits, upvotes & pyongs, follow people, create forums, direct message any user, and publish community rules. Also platform assigned different roles to the content writers according to their contribution. [Source](https://genius.com/Genius-how-genius-works-annotated)

* **Mendeley**: Mendeley provides research management system that includes annotations.[Source](https://www.mendeley.com/)

* **Google Sidewiki:** Although it was implemented as the most comprehensive web annotation application, it was closed in 2011 due to some criticism.

## Some Prominent Examples
![image](https://user-images.githubusercontent.com/103500947/194777958-8cfe8452-80f5-4b39-a05b-b2c39b58f772.png)
[Source](https://devopedia.org/web-annotation)

## Widely Used Newly Added Web Annotation Platforms
* zipBoard, 
* UserSnap, 
* PageProofer, 
* JIRA Capture, 
* BugHerd, 
* Scrible, 
* Hypothesis, 
* Diigo, 
* TrackDuck 
* Twiddla

## Web Annotation Architecture
Proxy-based: A proxy server merges web content and annotations. Browsers see the merged content. 
Browser-based: Original web content and annotations are merged at the browser end. This may be done via a browser plugin or by JavaScript served from the annotation server.
It's important to note that annotations are not necessarily stored at the publisher's server. They could be stored in a separate annotation server. Any third party can offer an annotation service that collects and organizes annotations. Such a service must be neutral to realize the ideals of an open collaborative web.

## The tools for Web Annotation
Annotator is an open-source JavaScript library that can be added to any website and thus enable annotations on it. Annotator can also be extended with plugins.

## Elements Of An Annotations Layer
Annotations may be considered as an extra layer of information on top of web content.
An interoperable annotations layer should be standardized. It should be an open framework. Annotations should be as granular as possible: parts of an image, specific lines of text, etc. It should support discovery and linking of annotations across different content formats (HTML or PDF). Likewise, content may have different versions and annotations should persist across versions.
Annotations can be private or public. Identities should be managed. To allow discovery and sharing of annotations, standard identifiers should be used. Notifications should be possible, such as notifying publishers when their content is annotated.
Readers should be able to selectively choose which annotations they wish to see when reading content. Annotations should be portable across services. It should be possible to link to other resources or programmatically annotate. Further tools can enable tagging and filtering of annotations.

## Challenges for Web Annotation
Interoperatibility is a challenge. Annotations created with one tool should be compatible with another. In other words, can we export annotations from one and import into another? When a browser has multiple tools installed, these tools should coexist in terms creating, editing and anchoring annotations

## Example
Alice has written a post that makes a comment about a particular web page. Her client creates an Annotation with the post as the body resource, and the web page as the target resource.
 
`{`
  `"@context": "http://www.w3.org/ns/anno.jsonld",`
  `"id": "http://example.org/anno1", `
  `"type": "Annotation", (annotation)`
  `"body": "http://example.org/post1", (post)`
  `"target": "http://example.com/page1" (web page)`
`}`
[Source](https://www.w3.org/TR/annotation-model/)

## Various Links and Resources

1) Hypothesis, annotation python libraries
- [https://web.hypothes.is/tools-plug-ins-and-integrations]()
- [https://github.com/judell/Hypothesis]()
- [https://github.com/kshaffer/pypothesis]()
2) Articles
- [https://medium.com/@atakanguney94/the-standardization-of-annotations-3c9a5115f5fe]()
3) Videos
- [https://www.youtube.com/watch?v=rj_mCLOLOCw]()
- [https://www.youtube.com/watch?v=87h0nYi-i9o]()
- [https://www.youtube.com/watch?v=YE4BYKvPQrs]()
- [https://www.youtube.com/watch?v=bR0TxJV6Cpc]()
4) Working Groups
- [https://web.hypothes.is/]()
- [https://annotator.apache.org/]()
- [http://annotatorjs.org/]()
