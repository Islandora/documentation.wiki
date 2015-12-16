## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

* Melissa
* Diego
* Aaron
* Mark (C.) :star:

## Agenda

1. Sprint updates
---

Diego and Danny (and others) working on updates to php services.
Build services based on silex framework.
Two services in progress, transactions and resources -- pass data through silex to fedora.
Silex services very slim, doing some basic verification of inputs / outputs.

Problem: fedora returning data with the host header of the requester, so when different ports used to access fedora than what fedora is using then the returned data doesn't match what is in fedora (sorry if not captured diego's explanation well).

Test example:

```
curl "http://localhost:8080/rest" -v -H "host:hey-we-don't-exist:8181"
```

Possible solutions: rewrite header? needs some more investigation.

Aaron brought up issue around vector locks and concurrency. Has been thinking about it, not ignoring it =)
Many possible techniques, but testing required with large data (hard problem).

Aaron suggestion: Define set of all interleaving messages, define behavior for each and test the scenarios.

Diego talked about high level architecture. Fedora as master is an easier scenario, but working with a "decentralized" cluster where data can be created in different places and needs to sync has difficult issues to work out (locking issues etc.). Big open issue. Aaron has some thoughts but needs to flesh out before discussing.

2. Drupal 8 Prospectus
---

https://docs.google.com/document/d/1kHxqt4mpQ_VkfBxty9V__aURnpNTQb1SjahLFyYwNVU/edit

Nick has been working on it. Aiming for draft in January. Present to roadmap committee -> then broader community, for informed decision by stakeholders.

3. Add docker-compose to chullo?
---

  * https://github.com/Islandora-CLAW/chullo/issues/29

Mark suggestion to make getting started with chullo as easy as possible. README with example was very good, but going from there to doing /seeing something would be great. That could just be better docs (i.e. pointing to Islandora-CLAW vagrant), but docker with compose good option for getting going quickly, running the examples etc. Mark has the bandwidth to maintain, although not expected to be much of a maintenance problem. Ideal approach would be to add repos to islandora-claw at docker-hub, could also add Vagrantfile (using docker provider) to make Docker installation easier for those with vagrant installed, but not docker. Many options, aim to keep simple while things are changing quickly. Will think through over Xmas.

4. ...feel free to add...
---

No additional topics.

---

Happy holidays!