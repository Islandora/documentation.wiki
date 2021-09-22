## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28
   * Chair rota
      * Mark 
      * Melissa 
      * Eli 🪑
      * Danny 
      * Rosie
      * Seth 

## Attendees
* Seth, Kirsta, Willow, Eli, Drew, Alex, Jordan, Melissa, Nat, Adam

## Agenda

1. Issue Roundup
   1. https://github.com/Islandora/documentation/issues/1900
   2. https://github.com/Islandora/documentation/issues/1899

1. PR Roundup
    1. https://github.com/Islandora/islandora/pull/839 
    1. https://github.com/Islandora/islandora/pull/840
    1. https://github.com/Islandora/islandora/pull/850
    1. https://github.com/Islandora/controlled_access_terms/pull/72
    1. https://github.com/Islandora/Alpaca/pull/80

1. [Proposal for Semantic Versioning from TAG](https://docs.google.com/document/d/1-QspwND2l-XsxLPUrAddpaqFcaTwBFiThZnliXnp0t0/edit)
1. Sprint Planning!
    1. [Islandora Steps to Sprint](https://docs.google.com/document/d/1tbeNawheSEPVe9AZPLWcGHNVLYClkXEvKFGN4jFghQk/edit?usp=sharing)
    1. [Revised Github Management Procedure](https://docs.google.com/document/d/1GJVl1VCm6opRtfWV5bc2Ii2MNapNFexpFqw1X0Ui0wE/edit?usp=sharing)
   

(Last 10 Minutes): Roundtable

## Minutes

### Issue roundup

Rosie will update new tickets with notes from the discussion - adding seems like a good idea, with warnings re: the stuff that doesn't work. We'd take this over rather than building the functionality from scratch. 

### Pull request roundup

https://github.com/Islandora/islandora/pull/839 - influence STOMP header messages. The only change to tokens is that they will have audience claim added to them. To test: pull down the PR, generate derivatives and index things in Fedora and Triplestore and ensure propagation is not broken. Shouldn't be any difference except for audience claim. 

https://github.com/Islandora/islandora/pull/840 - makes use of 839 to add the header. Should be tested with 839. 840 contains 839. Jared will review 839 & 40.

https://github.com/Islandora/islandora/pull/850 - fixes broken thing. Eli will test. 

https://github.com/Islandora/controlled_access_terms/pull/72 - from Jared per Seth's request. Can't use with older version with JSON-LD. Semantic versioning proposal will affect this (as it requires minor change)

https://github.com/Islandora/Alpaca/pull/80 - name change. Failing a on PR (not push). Jared will look at it. 

### Proposal for Semantic Versioning

[Proposal for Semantic Versioning from TAG](https://docs.google.com/document/d/1-QspwND2l-XsxLPUrAddpaqFcaTwBFiThZnliXnp0t0/edit) - Seth will send it out to community and review any feedback in this meeting next week. https://github.com/Islandora/controlled_access_terms/pull/72 needs to be on next week.

### Conclusions

* KS to add issues from doc to next week's tech call
* KS to begin issue cleanup 
* Next week's agenda: Semantic versioning feedback from community and related PR 72.

