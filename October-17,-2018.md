## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Alan Stanley
- Jared Whiklo
- Mark Jordan
- Minnie Rangel
- Natkeeran
- Paul Clifford :herb::ok_hand:

## Agenda

1. Islandoracon Oct 7 - 11, 2019
1. Hiccups with new Travis Github App
1. https://github.com/Islandora-CLAW/CLAW/issues/886 and https://github.com/mjordan/islandora_whole_object
1. https://github.com/Islandora-CLAW/CLAW/issues/948
    1. https://github.com/Islandora-Devops/claw-playbook/pull/80
1. https://github.com/Islandora-CLAW/CLAW/issues/959
    1. https://github.com/Islandora-Devops/migrate_7x_claw/compare/master...dannylamb:linked-agents?expand=1
1. ... (feel free to add agenda items)

## Minutes
### 1. Islandoracon Oct 7 - 11, 2019
- in Vancouver
- hoping for CLAW-related content
- prob at least 50/50 CLAW/7.x

### 2. Hiccups with new Travis Github App
- They expect you're a paying customer
- It's on its way to being fixed

### 3. https://github.com/Islandora-CLAW/CLAW/issues/886 and https://github.com/mjordan/islandora_whole_object
- Mark Jordan is working on D8 module dev
- He demoed it via screen share
- JSON-LD viz is of interest, it requires a JS package manager such as Yarn
- There are some existing views that will help
- Mark will share or ask for help as it goes

### 4. https://github.com/Islandora-CLAW/CLAW/issues/948
- https://github.com/Islandora-Devops/claw-playbook/pull/80
- It's ready to test now with a PR
- You should be able to re-export a feature and run tests
- Saves work for people who don't like chown-ing things

### 5. https://github.com/Islandora-CLAW/CLAW/issues/959
- https://github.com/Islandora-Devops/migrate_7x_claw/compare/master...dannylamb:linked-agents?expand=1
- improvements to the migration code
- less of a big deal for folks who want to take their data over as is (with Open Refine or the like)
- if you run this, all the collections migrate with all of the objects
- Also, it's creating taxonomy terms for Corporations and Persons
- You can do a lot with just YAML
- Be on the lookout for some PRs

### Next Steps
- Danny will work on documentation after these few issues
- Will focus on migrating from both 7.x and plain files in a directory

### Questions
- Q: Why is the default Max upload set to 32MB?
A: It's a default with Drupal projects
- Q: Can Flysystem use multiple sources?
A: yes, see (https://github.com/Islandora-Devops/claw-playbook/blob/master/roles/internal/webserver-app/tasks/drupal.yml#L12)