> ɹɑd [01:00]
> #startmeeting
> @Adam Zimmer @Sean Foerst @YL
> Hi, everybody! I'm the chair of this first meeting, but anyone can chair any subsequent meeting by typing "#startmeeting".
> The chair typically invites expected participants by @-mentioning them like I did above. But any participant may join without being mentioned.
> Participants each say "hi" or similar.
> To propose a topic, anyone may post with tag #proposedmeetingtopic
> If there are competing topics, the chair formally changes to such a suggested topic by typing "#topic " followed by the topic.
> #proposedmeetingtopic introductions

> Sean Foerst [01:02]
> #proposedmeetingtopic
> Which provider do you use to stream your music

> YL [01:04]
> pandora, spotify or youtube

> ɹɑd [01:04]
> #proposedtopic voice channel for this meeting
> #proposedtopic bootstrapping a network
> #proposedtopic github
> #proposedtopic server in golang, prototype client in react?
> #proposedtopic meeting times/days for future meetings
> #topic Which provider do you use to stream your musi

> Sean Foerst [01:04]
> I used Spotify as they seem to have the widest variety of music.

> YL [01:05]
> i sometimes use star101fm.com too....that's a bay area radio channel

> Sean Foerst [01:06]
> I no longer listen to broadcasting music over the airwaves

> ɹɑd [01:06]
> I think we should each be looking at these music services and identifying anything we really like about them as listeners.

> YL [01:08]
> i can research pandora  and my local radio channel..

> Adam Zimmer [01:08]
> hey rod
> sorry joining now

> Sean Foerst [01:08]
> I do like how they recognize the genres of music I listen to and  give recommendation to see if I will consider different artists

> YL [01:09]
> ..i can also take on youtube...

> ɹɑd [01:10]
> Cool. Maybe it would be helpful then to jot down how that genre-based discovery works in there and we'll see if we can turn that into a feature in the prototype music player/

> YL [01:10]
> :+1:

> Adam Zimmer [01:10]
> i am a spotify guy myself

> Sean Foerst [01:11]
> I do like how they have daily playlists based on your downloaded music and add a few different songs and artists in the mix.

> YL [01:11]
> ..there is slacker radio, people !

> ɹɑd [01:11]
> We don't have a UX designer on this project, so we'll probably be building on an existing open-source music player for the UI.

> Sean Foerst [01:11]
> They also have daily new releases based on genres

> YL [01:11]
> did you want me to reach out to Sarah ?

> ɹɑd [01:12]
> For the music discovery, though, we'll need to understand what the genres or other discovery dimensions are for the music players and servers to communicate.

> Sean Foerst [01:12]
> I listen to slacker on occasion

> ɹɑd [01:12]
> Yeah, if Sarah has time and interest, it would be great to have her join.

> YL [01:12]
> I bet she's game .... not much convincing needed ...

> Sean Foerst [01:12]
> As well as Bandcamp

> ɹɑd [01:13]
> I think people here should be able to send out invitations to this Slack. let me know if that's not the case.

> YL [01:13]
> Should i come up with a template so we can easily fill it up with our notes ...that way, discussions will be easier...

> Sean Foerst [01:13]
> Sound cloud is really popular for DJs to download their mixes for audiences to listen to.
> That would be a good idea

> ɹɑd [01:14]
> Ok, so can we each explore at least one music service we've talked about here and jot down any music-discovery or other interesting interface elements that we might want to use?

> Sean Foerst [01:15]
> Sounds good

> ɹɑd [01:15]
> Then maybe next meeting or offline we can talk through them and figure out how to compile the features into github issues or something.

> YL [01:16]
> Sounds like a plan

> Adam Zimmer [01:16]
> sounds good to me

> ɹɑd [01:16]
> I think we've drained tha ttopic.
> #topic bootstrapping a network
> I have some server software written, but so far I'm the only member of the network, so it's not really a network.
> I need someone to spin up a node.

> YL [01:17]
> .. i volunteer AZ...

> Sean Foerst [01:17]
> :+1:

> ɹɑd [01:17]
> That means downloading bitcoin and lightning-network software, downloading a blockchain, and installing some stuff like tor and golang
> Ok, good. I can help walk through all the steps, of course.

> Adam Zimmer [01:18]
> haha thanks yeeleng

> YL [01:18]
> .. this sounds so much more foreign than iphones, friends !

> ɹɑd [01:18]
> Yeah, really.

> Adam Zimmer [01:19]
> so, i am super busy for the next month guys. i won't be much help until after that
> i can do some research and do what i can in my free time for sure

> ɹɑd [01:19]
> Ok, good to know, Adam. In that case, I may end up checking in the first version to github without any code review.

> Adam Zimmer [01:19]
> i can def give you a code review rod

> YL [01:20]
> ...sounds like good ole days !

> ɹɑd [01:20]
> Cool. Thanks. When you do get time to spin up a node, let me know so we can get you set up.

> Adam Zimmer [01:21]
> its pretty quick right?
> the spinning of the node

> ɹɑd [01:21]
> Well, no, I don't think it's necessarily quick. Usually you'll need to provision a VM, which itself could take time.
> There are some tools to help, like Pierre's node launcher.
> But I'm not sure which approach to setting it up will be best for each person. Depends on if they have Windows, Linux....
> The first few nodes to spin up will be us figuring out how to document the steps etc.

> Adam Zimmer [01:22]
> ok
> maybe hold off on the code review for the first push then
> sorry in a month or so i'll be more freed up

> ɹɑd [01:23]
> Yeah, there's a part in there about tor where I'm not sure what to do until we try.

> Adam Zimmer [01:23]
> i can look at the code for now if thats helps?

> ɹɑd [01:24]
> Yeah, I guess I should tidy up what I have, push it to github, and give you a link.
> #topic github
> It would be good for @Adam Zimmer and @YL to be in the audiostrike org on github.
> https://github.com/Audiostrike
> Audiostrike
> Audiostrike protocol for music players and artists' servers. Pay artists bitcoin by Lightning to stream/download music. Photo: Josep Castells
> Repositories
> 2
> @AudiostrikeJan 14thAdded by GitHub
> Do either of you use github?

> YL [01:26]
> not after i left the fruit company...;-)

> Adam Zimmer [01:26]
> sure do

> YL [01:26]
> I'll get on it

> Adam Zimmer [01:26]
> my username is Vepar

> ɹɑd [01:26]
> Invited Vepar
> @YL , do you have an e-mail address to use for github? (edited) 
> If not, we can get you set up offline after thi smeeting.

> Adam Zimmer [01:28]
> got it, just bookedmarked the repo

> ɹɑd [01:28]
> #topic server in golang, prototype client in react?

> Adam Zimmer [01:29]
> i dont have any experience in golang but a ton in react

> ɹɑd [01:29]
> The server is written in go. I know that's not a specialty of Adam's but I bet he can read it well enough for a first pass casual review.

> YL [01:29]
> just signed up. username=leongyl42

> Adam Zimmer [01:29]
> yeah i'll prob be able to read whats going on for the most part

> ɹɑd [01:29]
> Invited leongyl42
> Cool. Then for the client player.
> I think react makes the most sense.
> I was first thinking to start with Android native,
> but we'll get more mileage out of react
> So it's OK to me if early versions don't have fancy Android native controls and such.
> I think there are some open-source music players written in react.

> Adam Zimmer [01:31]
> react-native then, right?

> ɹɑd [01:31]
> Well, I guess. I'm not super clear on how much more capability/difficulty that entails.

> Adam Zimmer [01:32]
> i think if you want to target mobile you need react-native

> ɹɑd [01:32]
> I imagine it needs some native access for what we're doing, so if react native is in your wheelhouse, we should look at what open-source players might already work that way.

> Adam Zimmer [01:32]
> its pretty easy to port though if you start out in pure react

> ɹɑd [01:33]
> I think I did that but now I don't remember what was react vs. react native
> ok
> I will take an action item of researching open-source players written in react native.
> #action @r251d to research native-react open-source music players
> #topic meeting times/days for future meetings
> I like once-a-week meetings if that works for you all.
> But flexible to suggestoins.
> What frequency, time, and day would work or not work for you going forward? I'll also want to check with Blake.

> Adam Zimmer [01:36]
> my schedule definitely varies but tuesdays are usually good i think
> 6pm pacific is my cutoff since thats 9pm my time

> ɹɑd [01:37]
> Makes sense. And you work during the day, so not much earlier?

> Adam Zimmer [01:37]
> yeah i usually work pretty late
> so 9pm is probably better than earlier

> ɹɑd [01:38]
> Ok, next meeting should be one week from this one. 2019-06-26 01:00 UTC, Tuesday evening at 6PM Pacific, 9PM Eastern.

> YL [01:38]
> okidoki

> Sean Foerst [01:38]
> Ok

> ɹɑd [01:38]
> Tuesday the 25th
> Ok, any other topics?

> Adam Zimmer [01:39]
> none here

> ɹɑd [01:39]
> #endmeeting
