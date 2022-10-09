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

