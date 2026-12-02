---
title: ActivityPub Rocks!
description: The open, decentralized social networking protocol of the W3C.
---

Don't you miss the days when the web really was the world's greatest
decentralized network?  Before everything got locked down into a handful
of walled gardens?  So do we.

<div style="text-align: center"><a href="https://www.w3.org/TR/activitypub/#Overview"><img src="/images/ActivityPub-tutorial-image.png" alt="ActivityPub tutorial image"></a></div>

Enter [ActivityPub](https://www.w3.org/TR/activitypub/)!  ActivityPub is a
decentralized social networking protocol based on the
[ActivityStreams 2.0](https://www.w3.org/TR/activitystreams-core/) data format.
ActivityPub is an official W3C recommended standard published by the
[W3C Social Web Working Group](https://www.w3.org/groups/wg/social/).  It provides
a client to server API for creating, updating and deleting content, as well as
a federated server to server API for delivering notifications and subscribing
to content.

Sounds exciting?  Dive in!

{{% box class="spec" %}}

## Specifications

| Name | Published standard | Ongoing work |
|------|--------------------|-----------------------|
| ActivityPub | [W3C Recommendation 23 January 2018](https://www.w3.org/TR/activitypub/) | [Latest editor's draft (2026)](https://w3c.github.io/activitypub/) |
| ActivityStreams | [W3C Recommendation 23 May 2017](https://www.w3.org/TR/activitystreams-core/) | [Latest editor's draft (2026)](https://w3c.github.io/activitystreams/) |
| Activity Vocabulary | [W3C Recommendation 23 May 2017](https://www.w3.org/TR/activitystreams-vocabulary/) | (now part of the ActivityStreams draft) |

To understand the whole ActivityPub stack as it is commonly implemented, also read:

* [ActivityPub and WebFinger](https://swicg.github.io/activitypub-webfinger/)
* [ActivityPub and HTTP Signatures](https://swicg.github.io/activitypub-http-signature/)
* [Data Portability in ActivityPub](https://swicg.github.io/activitypub-data-portability/)

{{% /box %}}

## Why you should care

{{% cards %}}

{{%   card %}}

## For developers

* Reach people on an existing network, no need to start with 0 users
* No dependence on a 3rd-party controlled platforms and their whims
* Open, patent and royalty free

{{%   /card %}}

{{%   card %}}

## For publishers

* Make journalism followable
* Direct relationships with readers
* Reader engagement across platforms

{{%   /card %}}

{{%   card %}}

## For you and me

* Many interoperable platforms to choose from
* Many without ads
* No algorithms you don't want

{{%   /card %}}

{{% /cards %}}

{{% box class="implementers" %}}

## Hey, Implementers!

We're so stoked to have you implementing ActivityPub! To make sure ActivityPub implementations
work together, we have:

### Places for developer discussion:

In English:

* **[Discussion forums](https://socialhub.activitypub.rocks)**: Discourse with ActivityPub support
* **[Discussion forums](https://activitypub.space)**: NodeBB with ActivityPub support
* **[Developer chat](https://matrix.to/#/#fediverse-developer-network:matrix.org)**: Matrix
* **[Developer and standardization chat](https://webirc.w3.org/)**: IRC channel #social

Beyond  English:

* In Catalan: **[agora.fedi.cat](https://agora.fedi.cat)**
* In Korean: **[fedidev.kr](https://fedidev.kr)**

### Implementations and usage:

* **[FediDB](https://fedidb.com)**: Fediverse Network Stats
* **[Fediverse Observer](https://fediverse.observer/stats)**: Fediverse Network Stats
* **[The Federation](https://the-federation.info)**: Fediverse Network Stats

### Documentation:

* **[Guide for new ActivityPub implementers](https://socialhub.activitypub.rocks/pub/guide-for-new-activitypub-implementers)**:
  Community edited and unofficial, but useful!
* **[Evan Prodromou: ActivityPub](https://www.oreilly.com/library/view/activitypub/9781098162733/)**: Book published by O'Reilly
* **[ActivityPub Primer](https://www.w3.org/wiki/ActivityPub/Primer)**: Community-edited Wiki
* **[Understanding ActivityPub](https://seb.jambor.dev/posts/understanding-activitypub/)**: Blog post by Sebastian Jambor
* **[How to make friends and verify requests. Implementing an ActivityPub inbox](https://blog.joinmastodon.org/2018/07/how-to-make-friends-and-verify-requests/)**:
  Blog post by Eugen Rochko from the Mastodon project
* **[FediDevs.org](https://fedidevs.org)**: Developer documentation and community
* **[SocialDocs](https://socialdocs.org)**: Comprehensive developer resource for ActivityPub, Mastodon, and the Fediverse

### Interactive exploration:

* **[ActivityPub.academy](https://activitypub.academy)**: A modified Mastodon instance for
  interactive protocol exploration
* **[httpsig.org](https://httpsig.org)**: Try out HTTP signatures (RFC 9421) interactively
* **[Fediverse Schema Observatory](https://asml.cyber.harvard.edu/fediverse-schema-observatory/)**: tracks
  the types and shapes of data exchanged between ActivityPub servers

### Libraries:

* **[Fedify](https://fedify.dev)**: TypeScript federation framework
* **[Fedipub](https://fedipub.dev)**: Engine that brings ActivityPub to Ruby on Rails applications
* **[ActivityPub for Elixir](https://github.com/bonfire-networks/activity_pub#activitypub-for-elixir)**: federation library for Phoenix apps

### Testing:

* **[activitypub-testing](https://activitypub-testing.socialweb.coop/implementation-guide/)**: Implementation Guide
* **[FediTest](https://feditest.org)**: Testing distributed, heterogeneous systems with complex protocols
  such as the Fediverse.
* **[BrowserPub](https://browser.pub)**: A browser for exploring ActivityPub and the fediverse.

### News:

* **[Connected Places](https://connectedplaces.online/)**: Newsletter about the open social web
* ... and see below!

### Events:

* **[Open Social Web Events](https://fediforum.org/events/)**: curated by FediForum

### Ongoing standardization work:

* **[SocialCG](https://www.w3.org/community/SocialCG/): W3C Community Group** that advances the federated
  social web including ActivityPub
* **[SocialWG](https://www.w3.org/groups/wg/social/): W3C Working Group**, re-chartered in 2026, that will
  produce the next revision of the ActivityPub standard

### Other resources:

* **[Delightful fediverse clients](https://delightful.coding.social/delightful-fediverse-clients)**:
  Curated list of module and desktop apps for accessing the ActivityPub network
* **[Delightful fediverse experience](https://delightful.coding.social/delightful-fediverse-experience/)**:
  Curated list of decentralized social networking software based on ActivityPub
* **[Delightful fediverse development](https://delightful.coding.social/delightful-fediverse-development/)**:
  Curated list of resources for developers creating software based on ActivityPub
* **[FediForum Connect](https://connect.fediforum.org/)**: Curated list of open social web
  products and services for organizations, communities and creators

{{% /box %}}

## ActivityPub News

* {{% pageref "news/blog-posts-with-activitypub-updates-have-moved-to-wordpress-on-the-w3cs-website" %}}
* [Older news](/news/)

{{% box %}}

## About this Site

This site is maintained by the Web Task Force of the Social Community Group in the W3C,
the current steward of the ActivityPub stack of standards.

To learn more about the SocialCG and how to participate, go to its
[home page](https://www.w3.org/community/socialcg/).

To contribute to this website, come to a Task Force meeting (see
[SocialCG calendar](https://www.w3.org/groups/cg/socialcg/calendar/))
or submit an issue or pull request
[on Github](https://github.com/swicg/activitypub.rocks).

{{% /box %}}
