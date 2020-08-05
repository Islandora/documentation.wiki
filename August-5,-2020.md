## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees

- Daniel Lamb
- Melissa Anez
- Don Richards
- Seth Shaw
- Alan Stanley
- Cary Gordon
- Willow Gillingham
- Eli Zoller
- Debbie Flitner
- Rosie Le Faive :star2: :muscle: 
- Jared Whiklo
- Jordan Dukart
- Jonathan Green
- Yamil Suarez
- Adam Vessey
- Alexander O'Neill

## Agenda

1. Please fill out the [community survey](https://docs.google.com/forms/d/1Y7Gdlq31Jn-OQ8lfPR9fgc7FS0l3k3Vhq3VK99FG-Tw)
1. The Last Islandora Online - IRs
    1. Registration links and schedules can be found [here](https://islandora.ca/events/islandora-online-2020)
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1572
    1. https://github.com/Islandora/documentation/issues/1571
    1. https://github.com/Islandora/documentation/issues/1570
    1. https://github.com/Islandora/documentation/issues/1565
1. Open PRs
    1. https://github.com/Islandora/documentation/pull/1569
    1. https://github.com/Islandora/migrate_islandora_csv/pull/36
    1. https://github.com/Islandora/islandora/pull/783
    1. https://github.com/Islandora/islandora/pull/782
    1. https://github.com/Islandora/openseadragon/pull/26
    1. https://github.com/Islandora/controlled_access_terms/pull/50
1. _Feel free to add agenda items..._

## Minutes

1. Fill out the community survey. 
    1. Really, go fill it out. It'll determine what should we do next. Feel free to do multiple entries per organization.
1. Final Islandora Online - Institutional Repo's - next Tuesday! 
    1. Still lots of spots! Bring your friends. 
    1. The time's easier than last week, if last week was too early for you.
1. Issue Roundup
    1. 1572 - use case of compound objects, with a slider to go between different PDF viewers (not a multipage, from different 'child' objects). Using this allows for a nicer UI experience. instead of different-sized openseadragon's you just get one size. S. Shaw demo'ed a view including pictures and pdf's about neon signs, from dams.library.unlv.edu.  (used a cool custom flexslider that showed openseadragon or pdfjs, depending on the child's type!)
    1. 1571 - PDFs aren't working, in ISLE or otherwise. Might be related to cross-origin things being detected??
    1. 1570 - gif's get turned into jpg service files, and we lose out on the gif fun. Most modern web animations aren't gifs anymore, so we should consider alternate types as a service file. It looks like MP4 might be the best, while WebP isn't supported in Safari yet https://www.macrumors.com/2020/06/22/webp-safari-14/
    1. 1565 - how to loslessly do MODS migration. Ugh. Part of it is 'done' in the 7x migration defaults, part of it is a huge scoping project.
1. Open PRs
    1. Merged!
    1. Much discussion ensued! Including renaming the 'file' column in the CSV, adding migrations of 'collections', and bringing in 'subjects' (since migrating subjects with terms and URI's isn't intuitive, and would be a more advanced migration...) 
    1. Can be pulled!
    1. Can also be pulled!
    1. Seems the best way to 'ship with seadragon'. 