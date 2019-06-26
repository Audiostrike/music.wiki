```
ɹɑd [01:00]
#startmeeting
@YL @Adam Zimmer @Blake Phillips @OtherSteve
Hi, team. This may be a nice short meeting. I have just two topics:
#proposedmeetingtopic https://github.com/Audiostrike/music/pull/3
rodasmith
#3 prototype austk server
Bootstrap the network with a command-line interface to run a node that serves mp3 files.

Use `austk -help` for help.

On the first run, initialize the database with `-dbinit`.  
Add an mp3 file with `-add filename.mp3`.  
The server signs replies using lnd grpc. When connected to another peer with `-peer`, it retrieves art and checks signatures against any artist pubkeys it knows.
Audiostrike/music | Jun 19th | Added by GitHub
#proposedmeetingtopic https://github.com/Audiostrike/music/pull/4
rodasmith
#4 Clarify readme, "fans" buy music, react
Update the readme per findings of the first team meeting (i.e. the first music player will be in react native) and clarification that "fans" are the listeners who insist on directly paying the artists they love.
Audiostrike/music | Jun 19th | Added by GitHub
Any other topics?
#topic https://github.com/Audiostrike/music/pull/3
There's not really anyone actively reviewing it, but when Adam or Steve get a chance it could use feedback.
YL and I will be using the code in that branch to get our nodes connected.
So there's no urgency, but any feedback would be welcome.
Moving on,
#topic https://github.com/Audiostrike/music/pull/3
This one could be reviewed by anyone. It's an update to show that we're going to use react native for the first player, and some clarifying text. If anyone (doesn't have to be a developer since it's text) would review that change, that would be swell.

YL [01:06]
I can do it ...

ɹɑd [01:06]
Yay
#action @YL to review https://github.com/Audiostrike/music/pull/3
Beyond those topics, I don't have any topics for now.

YL [01:07]
:raised_back_of_hand:

ɹɑd [01:07]
So, we'll keep this short.
#endmeeting
```