[13-03-01 9:04:02 AM] Kirsta Stapelfeldt added David Wilcox to this conversation
[13-03-01 9:04:02 AM] Kirsta Stapelfeldt added David Wilcox to this conversation
[13-03-01 9:04:20 AM] Kirsta Stapelfeldt added Mark Leggott, Paul Pound to this conversation
[13-03-01 9:04:32 AM] Kirsta Stapelfeldt added Jonathan Green to this conversation
[13-03-01 9:04:35 AM] Kirsta Stapelfeldt: Hi guys
[13-03-01 9:04:53 AM] Donald Moses: hello
[13-03-01 9:04:55 AM] Paul Pound: morning
[13-03-01 9:04:56 AM] Kirsta Stapelfeldt: Sorry to be late starting the group chat. Mark said he would be late coming in today. All that Donald and I can think about that we might discuss is the releases
[13-03-01 9:05:12 AM] Kirsta Stapelfeldt: What about you Paul? Anything you would like to put on an agenda?
[13-03-01 9:05:29 AM] Kirsta Stapelfeldt: David writes: "not really - we're in the middle of sprint that includes mostly client-specific stuff. Jonathan packaged RC2 which is up on releasetester. planning on doing a full release after this sprint if no other majot issues arise"
[13-03-01 9:05:39 AM] Donald Moses: k
[13-03-01 9:05:53 AM] Kirsta Stapelfeldt: If RC2 is tagged, maybe I should ask Melissa to send out a notice. We're sending out a 6 RC1 today.
[13-03-01 9:06:00 AM] Paul Pound: yeah i don't have much I've been in a fedora futures sprint for the last week and a bit
[13-03-01 9:06:53 AM] Kirsta Stapelfeldt: 6 code is pretty much ready to go, but we can't release the VM until we can have the finalized 7 code. So, Melissa's focusing on documentation and sandbox stuff. She'll probably flip to the 7 docs now that the release tester is updated.
[13-03-01 9:06:57 AM] Kirsta Stapelfeldt: And Daniel's been helping us there.
[13-03-01 9:07:16 AM] Kirsta Stapelfeldt: David - when do you think we'll move from RC2 to the full release? And, are you guys providing release notes?
[13-03-01 9:09:05 AM] David Wilcox: probably at the end of this sprint if no major issues arise. I'm going to try to gather together some release notes
[13-03-01 9:09:51 AM] Kirsta Stapelfeldt: Thanks David. We can format/formalize them up on our end, even if you just want to send over a point-form list.
[13-03-01 9:10:05 AM] Kirsta Stapelfeldt: End of this sprint is next Friday, right?
[13-03-01 9:11:14 AM] David Wilcox: yes it is
[13-03-01 9:12:01 AM] Kirsta Stapelfeldt: Okay. Would it be possible to package up the release next Wednesday to give us a couple of days for sandbox and VM, or do you want to say you'll package next Friday (and we'll send the release next Wednesday?)
[13-03-01 9:12:29 AM] Kirsta Stapelfeldt: I'm happy to do voice if folk prefer
[13-03-01 9:13:04 AM] David Wilcox: I'm assuming we'll package closer to Friday and plan to send it out the following week
[13-03-01 9:14:03 AM] Kirsta Stapelfeldt: Sounds good. And can you provide the release notes in that same timeline, do you think?
[13-03-01 9:14:52 AM] David Wilcox: Yeah I'll work on those next week. It'll basically just be a feature summary and some notes on known issyes
[13-03-01 9:14:57 AM] David Wilcox: *issues
[13-03-01 9:15:12 AM] Kirsta Stapelfeldt: perf. Okay so the conclusions are (I'll paste this into notes):
[13-03-01 9:15:46 AM] Kirsta Stapelfeldt: 1. Notify dev list of RC2 for Islandora 7 and RC1 for Islandora 6 today.
[13-03-01 9:16:12 AM] Kirsta Stapelfeldt: 2. Packages and notes to be delivered next Friday, with the release scheduled tentatively for next Wednesday.
[13-03-01 9:16:20 AM] Kirsta Stapelfeldt: Sound good?
[13-03-01 9:16:36 AM] Donald Moses: yep
[13-03-01 9:17:21 AM] Kirsta Stapelfeldt: k. David - any issues/concerns there? Is the latest version of image annotation on release tester?
[13-03-01 9:17:43 AM] David Wilcox: it is but it doesn't work with the latest code
[13-03-01 9:18:01 AM] Kirsta Stapelfeldt: and we don't have Paul, so it's probably getting removed from this release. Is that right?
[13-03-01 9:18:21 AM] Kirsta Stapelfeldt: (Donald?Paul?)
[13-03-01 9:18:28 AM] David Wilcox: yeah, Paul said he'd have a look when he gets a chance
[13-03-01 9:18:38 AM] David Wilcox: but it won't be packaged with the release
[13-03-01 9:18:48 AM] Donald Moses: paul is committed until next wednesday
[13-03-01 9:19:04 AM] Donald Moses: i believe the code is ready and needs to be tested
[13-03-01 9:19:21 AM] Kirsta Stapelfeldt: David is saying it doesn't work with RC2
[13-03-01 9:19:21 AM] Kirsta Stapelfeldt: ?
[13-03-01 9:19:56 AM] Paul Pound: it shouldn't take long to fix we have it running with pretty recent code but the code was always just upgraded i haven't done a fresh install with the latest code so some of the installer stuff may have changed
[13-03-01 9:20:22 AM] Donald Moses: so i'm guessing that it won't be in this release
[13-03-01 9:21:45 AM] Kirsta Stapelfeldt: Maybe we can do a separate release a few days later. But yeah, seems like we should get this out the door asap. Okay, I'll let Melissa know about the RCs, and paste this Skype into a notes page. Anything else, or should we call this a Roadmap meeting? (Anything we should discuss re: Fedora Futures? I'm guessing that can be for next time once the sprint is done...)
[13-03-01 9:22:23 AM] Paul Pound: yeah i have a link to a wiki that gives a good description of where were at one sec
[13-03-01 9:22:45 AM] Paul Pound: https://github.com/futures/islandora/wiki/Islandora-on-FCREPO4
[13-03-01 9:23:11 AM] Kirsta Stapelfeldt: awesome. I'll make sure that makes it into notes.