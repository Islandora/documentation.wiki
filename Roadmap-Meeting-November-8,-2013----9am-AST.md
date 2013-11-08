* Attending: Melissa Anez, Paul Pound, Nick Ruest, Kirsta Stapelfeldt, Donald Moses, Mark Leggott

* Apologies: Greg Colati, David Wilcox, Jonathan Green

# Old business

* Update on call for volunteers: https://docs.google.com/document/d/1JFNpCXENVwOsJjf8uX8-txyGFfTP4lftGzHiwn1lTqo - Further steps with Hydra?

* Islandora Camp updates

* Review on [CLA](https://docs.google.com/document/d/1mJj1ex67pkbwwlpS4LwPvHCRQ6UkgEW_b1-zTYVH0-Y) and [Software Acceptance Procedure](https://docs.google.com/document/d/1YpimqZeiwvIx94dgmJRBKRmF2gVqt5Jh3dVnJt9uyoE) - minor changes

* Review draft Resources Page/document: http://islandora.ca/resources (unpublished) and https://docs.google.com/document/d/17oRgOku0Zg81GD-bBA4n0YJd8TEC4tiQo0eD7Z-CsWs

# New Business

* Review Islandora Committers in GitHub
* Community Concern (Michael Kutscher <m.kutscher@bundesarchiv.de>) re: JWPlayer

> But actually we worry about the audio-/video solution pack! Martin
 Henneka checked the traffic outcome and noticed that jwplayer connects
 to jwpcdn.com and jwpltx.com.
 On jwpcdn.com the player downloads a javascript and a picture. The
 downloaded code contains the call to jwpltx.com. By accessing
 jwpltx.com the player transfers the whole url to the selected
 audio-/video-file and some ‘encrypted data’ to the website. This seems
 to be an external usertracking!
 Due to german privacy-laws user-tracking like this is not allowed for us.
 Additionally this mechanism allows the player to do even more –
 potentially nasty - things in the future! I had a discussion with Daniel Jettka from Hamburg about that. It was a new information for him.

> Do you already know about this behaviour of jwplayer and what do you
 think about that?

* UPEI Code updates
    * port of islandora_xmlsitemap to D7
        * https://github.com/roblib/islandora_xmlsitemap
    * addition of Refworks import for Scholar D7
        * https://github.com/roblib/islandora_refworksxml_importer