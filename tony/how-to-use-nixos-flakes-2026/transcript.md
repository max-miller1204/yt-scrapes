# How to Use NixOS Flakes (2026 Edition) | Full Install Guide

- **Channel:** tony
- **Published:** 2025-07-26
- **Duration:** 19:58
- **Views:** 28,824
- **URL:** https://www.youtube.com/watch?v=v5RK3oNRiNY

---

## Transcript

[Music]
What's up, guys? My name is Tony, and
today I'm going to give you a quick and
painless guide on Nyxos Flakes. Even
though flakes are still technically
marked experimental, they are stable
enough that most advanced users rely
heavily on them. In short, flakes let
you pin package versions, so even if
something upstream breaks, your setup
won't. You're in full control of when
and what gets updated. At the end of
this guide, you will no longer be using
channels, and you'll be ready to deploy
a Nyxos Flake to multiple systems. Today
we're going to show how to set up Flakes
using Nyxos and show a few ways on how
to install and configure programs in
Nyxos using a Flake as your config file.
Let's get into it. All right, for the
installation process, let's go ahead and
head over to nixos.org and click
download. Normally, I'm a big fan of the
minimal installation ISOs because, as I
said before, it's just like 10 shell
commands and you're ready to go. But for
purposes of today's tutorial, we're
going to go with the KDE Plasma GUI
installer. If you're interested in
seeing how to install Nixos using the
minimal ISO, check out my previous Nyxos
installation tutorial. So, let's grab
this 64-bit AMD download ISO file. All
right, the first step is to load up this
ISO image and go down to this Nixos
Plasma LTS installer and just hit enter.
All right, so we have this KD Plasma
Calamari install wizard here. So, we're
going to go ahead and run through this.
This is basically a next simulator. So,
click next there. And we're going to set
our time zone. For my situation, I'm in
Los Angeles. So, I'm going to go ahead
and select that and hit next. Keyboard's
going to be default for me. So, my name
is Tony. And my password is going to be
1 2 3. We're going to uncheck this box
to require strong passwords. We are
going to use the same password for a
root account. Go ahead, hit next. And
here we're going to select plasma. For
the purpose of this tutorial, we are
going to be using this desktop
environment. However, I strongly
encourage checking out something more
minimal like i3 or DWM or even on the
wayland side of things, you can check
out Hyperland or DWL or something like
that. Those type of minimal window
managers are going to secure you
longevity and really allow you to be
more consistent with keybinds in the
long term. But as I said, for the
purpose of this tutorial, we are going
to use this plasma desktop environment.
So again, Richard Stallman would not be
happy here, but we are going to check
this box for unfree software because we
may need some proprietary drivers. Now,
if you know you don't need any
proprietary drivers or anything like
that, you can go ahead and leave this
box unchecked, but that discussion is
going to be for another video. Let's go
ahead and click next. And today, we're
going to be using the default partition
scheme here by just selecting erase
disc. And we will put a swap on with no
hibernate. We're going to skip the
encryption for today because again, this
video is about flakes. It's not about
encryption, but which but which but
which you can feel free to check out my
Artics installation tutorial to learn
more about encryption. All right, let's
go ahead and click next. And this all
looks good here. So, we'll go ahead and
click install. Let that rip. I'm going
to let this finish and I will see you in
a minute.
All right, that looks like the
installation is ready to go. So, let's
go ahead and restart now and hit done.
And here we see right off the bat the
Nyx OS systemd screen. And we'll take a
note later on this, but this tells us
which Nyx OS version we are on. This is
where you're going to be able to revert
back to a previous state if need be. And
again, we'll talk more about that later.
So, let's jump right into this by
hitting enter on this Nyxos.
And there we go. We see the STDM greeter
screen for KD Plasma. Looks like we are
on Wayland, which is great. Let's jump
right into it. Let's log in with our
password that we created.
All right, beautiful. So, the first
thing that I want to do here is jump
right into a terminal. So, let's do that
here on plasma. We have console as the
default terminal. So, we can open that
by hitting the super key and searching
for console. And there it is. Now, let's
go ahead and switch over to the root
user here by typing su.
And we can clear that. And let's change
directory to etsy nixos. Now, if we look
at this directory, we do see
configuration.nix and hardware
configuration.nix. We're not going to be
touching hardware configuration.nix
because that's just going to be very
specific for whatever hardware you're
on. But configuration.nix is where we're
going to be editing all of the programs
and all of the system information. So,
let's go ahead and open that file here.
And what we're going to do to open that
is we're going to type kate
configuration.nix
because we don't actually have Vim
installed yet and I refuse to use nano.
So, the first thing I need to do is
actually install Vim. So, I'm going to
go ahead and scroll down with my mouse
for the last time in this video. And in
the environment system packages section,
I'm going to add Vim. And I'm also going
to add Ghost TTY. Normally, I install
something like Elacarity or ST, but I
figured I'd shake things up for this
tutorial and use Ghost TTY. Now, this is
the Ghost TTY documentation page. I'll
drop a link to this below. The subscribe
button, but this is going to be great
because there's really zero
configuration required in ghost tti out
of the box is pretty good. So, we'll go
ahead and install that. Now, one helpful
resource I like to look at when I'm
installing packages on Nixos is my
nyxos.com. And for me, I can use this to
figure out what the package is named.
So, for ghost tty, I just search ghost
tty here. And it looks like it's just
nyx packages ghost tty. So, that's
great. We can just slap that right into
the environment. Packages list and be
good to go. Now, if you're not somebody
who's comfortable using something like
Vim, feel free to just use Kate for the
rest of this tutorial or just install
your preferred text editor here. So
whether that's VS Code, Emacs, Helix,
what have you, you can just add that to
that system packages list. And in this
Nixxos config file, that's where you're
going to put the name of programs that
you would like to install on your setup.
And again, we're at my nixo.com. And if
you are somebody who uses Helix for
example, we'll just search Helix. And it
looks like the name of that package is
just Helix. If you're a VS Code guy, VS
Code looks like that package is just
called VS Code. So you just would take
the name of that package and put it
right in this list here. So we just type
VS Code Helix, what have you. For me,
I'm just going to be using Vim today. So
all I need to do is save this file and
rebuild Nixos. So I went ahead and saved
that file here. I'm back in the terminal
here. And now I can run Nixxos rebuild
switch.
And that's going to go ahead and install
those packages that we just specified.
So I'll see you in a minute.
All right, looks like that's good to go.
And test that by just typing Vim. And
there we go. Beautiful. We have access
to Vim. Let's go ahead and move on to
the next section. All right, let's go
ahead and close console here. And let's
open up Ghosty or Ghost TTY, however you
want to pronounce it. And there we go.
So we've got Ghosty here. Beautiful Jet
Brains mono default font. Looking good.
Now let's go back to the root user here
with su. Let's get our password going.
And let's go back to that directory etsy
nixos.
And again we see this configuration.nix
file and we see the hardware
configuration.nix file. So let's open up
that configuration.nix file again. And
for me I'm going to use vim for that. So
vim configuration.nix.
And again, for you guys, if you don't
want to use Vim, you can use VS Code,
Kate, whatever you installed just now.
And here we see that file again. So, I
went ahead and stripped a lot of the
comments out of this file just to make
it more condensed so I can explain
things better and give you guys more
real estate on the screen recording. So,
let's go ahead and navigate down to host
name. And I'm going to change my host
name here to Nixos Flakes BTW
because I'm using Nixos Flakes, by the
way. And you can change your host name
to whatever you want, but that's just
what I'm going to go with. And let's go
ahead and enable Nyx Flakes now here. So
go ahead and enter a new line and type
nyx settings.experimental
features. And we're going to make that
equal to bracket nyx command cuz we need
access to the nyx commands. We're going
to be using that to initialize our first
flake and flakes and close that out and
ensure we add a semicolon there. Looks
like that's good to go. So we can go
ahead and save this and quit that file.
and clear that and we can run nixos
rebuild switch and that is going to
enable flakes on our system. All right,
let's clear that. Now we have enabled
flakes. We're in that Etsy Nyx OS
directory. We have Nyx command
available. So let's go ahead and type
nyx flakeinit
and that's going to initialize our first
flake. That's going to be flake.nix. So
let's check that file out. It's going to
be vim flake.nix. And this is, as the
description says, a very basic flake.
I'm going to clean up some of this white
space here.
And now we have a situation where we're
looking at a file that we don't really
know what it does. We don't know what it
says or means, but we're going to
explain a little bit of this. And and we
are on the Nixos official Flakes wiki
here. And we do see the flake in it
template. And again, this file looks a
little bit confusing at a glance. It's
got inputs, it's got outputs, etc. I'm
not going to get too technical, but to
make sense of it, all it's going to be
doing is pulling in a specific version
of Nyx pkgs and using that to build your
system config. Nothing more, nothing
crazy. So, let's jump into it. And as we
see here on the Nixos wiki under the
Nixxos system configuration, defining
Nixxos as a flake section. We are going
to look at this example flake and use
this block here for our outputs. So, we
can go ahead and delete these lines here
and just add nixos configurations
nixos-fl
because that's the name of my host name.
And we're going to set that equal to nyx
packages.lib.nixos
system. And within that, we are going to
set the modules to/configuration.nix.
And so top down, what this file does for
us is we're pulling from the unstable
branch of Nyx packages, which means all
of our packages are coming from that
branch. But which packages get installed
is still going to be defined in our
configuration.nix file. So we're telling
the flake to use configuration.nix as
our system config module. And here you
can specify other modules. So for
example, if you're going to use home
manager, which I highly recommend, and
you should check out my home manager
tutorial video if you're interested in
setting that up, you can slap that in
here as another module. But for today,
we're just going to use
configuration.nix as our only module. Go
ahead and save this flake here and quit.
If we take a look at our directory, we
have configuration.nix nix flake.nix and
the hardware configuration.nix files.
Since our flake is in etsy/nixos
and the host name in our flake.nix file
matches our actual host name and we can
check that by typing host name. We do
see that it says nixos flakes. By the
way, we can just run nixos rebuild
switch and it will autodetect everything
and generate our flake.lock file. So
let's go ahead and do that. nxos rebuild
switch. And there you go. We're
downloading the unstable version of Nyx
packages. I'll let that finish and I
will see you guys in a minute. All
right, that's complete and now we've got
our flake.lock file set up. So before we
talk about that flake.lock file, I want
to say one thing about the host name. So
please note if your host name is
different in the flake than your system
host name, you're going to need to
specify it with that nyxos rebuild
switch command. And the way to do that
is simply to append the host name to the
flake parameter like so. But for me in
my situation, I've set up the flake.nix
next file to be pointing to my actual
system host name. So, we're good to go.
Let's clear this and let's take a look
at that flake.lock file.
So, what is this? Basically, flake.lock
records exactly which version of Nyx
packages and any other Flake inputs
you're using down to the specific
commit. That means that every package in
your system is now locked in time.
So, if I run Nix Flake update, that
should update the flake.lock file. And
once that flake.lock lock file is
updated. I would run nixos rebuild
switch again. And it's in theory going
to take new versions of new packages.
But since I just installed all these
packages, we've got nothing to update
here. It's going to be nyx flake update
and nxos rebuild switch. Now, if you're
coming over from arch, that's going to
be the equivalent for you of the
pseudoacman- syU command. Or if you're
coming over from a Debianbased
distribution, it's going to be your
pseudoapp update, pseudoapp upgrade
commands. and that'll come in handy
later when you need to update your
packages. Let's go ahead and clear that.
The beautiful thing about these flakes
is that now if I want to use the exact
same setup on another machine or clone
it 6 months from now, I can just copy
the flake.lock file and get the same
package versions. So, not only will I
have the same packages, I'll have the
same versions of the same packages. This
means that if I have a system in a
working state, I can hand off this
flake.lock lock to one of you guys or
myself on my laptop and I can sleep well
knowing that that system will work
exactly as as it should. So let's go
ahead and install a few more programs
and we will jump into the next step
which is version controlling the flake
setup. All right, let's jump into that
configuration.nix file again. And
because we've specified that system
packages variable in our flake, it is
going to be pulling these packages from
that Nixxos unstable branch. So let's go
ahead and add a couple programs here. We
need git to version control these. We're
going to need teal deer to show off
that. Let's get some other pretty handy
programs. Let's get xclipip and let's go
ahead and grab bat. And these are some
very minimal programs here. And we're
going to pull all these from that Nixxos
unstable branch of the Nyx packages
repository. All right, let's go ahead
and close that out. Save and quit that
file. And let's go ahead and run Nixxos
rebuild switch one more time. Beautiful.
Take a look at some of those programs.
Let's take a look at bat. Let's run bat
on the flake.nix. And there we go. We've
got bat installed, which is nice little
program that is a drop-in replacement
for cat. It prints the file to the
terminal and has some nice syntax
highlighting and line numbers. And
that's beautiful. All right, let's go
ahead and clear that. Let's move into
how people actually use flakes. Now,
most people don't store their flakes or
their config file in Etsy Nixos. Now
that is the default location but people
tend to put that in a dot files
directory so they can share it with
others or reproduce it on other systems
using version control in their own user.
So let's go ahead and start the process
of doing that. Let's go ahead and exit
the root environment here and let's make
a new directory here for these config
files. tilda/nixos
flakes by the way. All right, we're in
there. Now let's copy the necessary
files into that new directory. We'll do
pseudo cp etsy nixos star just to get
everything. And we'll move that into
nixos flakes by the way. And there's
that beautiful password icon. And let's
run tree on that new directory. And
there we go. Now you'll see we do have
that hardware configuration.nix file. We
don't need to be version controlling
that because every hardware is going to
have different configuration with that
file. So let's go ahead and work around
that. Let's go into that directory and
let's open that configuration.next nix
file and we need to change this path to
explicitly tell us to point to Etsy
Nixos hardware configuration.nix. So
that'll import the hardware
configuration file directly from the
Etsy Nixos directory and that way we
don't actually have to version control
this hardware file cuz like I said
that's going to be machine specific. So
let's go ahead and save and quit that
file. Now that we've changed the path of
the hardware configuration file to
explicitly point to Etsy Nixos, we can
just remove this file from this
directory. We don't need it anymore. So
let's just rm hardware
configuration.nix.
Now we can do a get init to initialize a
git repo here. And just to be safe,
let's make this get ignore file. So
let's echo hardware configuration.nix.
Let's output that into a.get ignore
file. And let's do git add dot and we'll
do a git commit-m
first commit. By the way, now I went
ahead and created the repository on my
GitHub. So, we'll do a git remote add
Tony https
github.com/tononybanters
nixos flakes btw.getit.
And we'll do a get remote-v to go ahead
and list that out. Make sure that looks
good. And it does look good and clear
that. And we should be able to do a get
push tony master. So, I'll go ahead and
type my username here. My password is
going to be super secure. So just going
to fast forward here. All right, we have
pushed our changes to that branch and we
are good to go. And now we see that
repository on GitHub. We've got our
Nyxos flake.nix and we've got our
flake.lock file. So we're good to go. So
we're ready to move on to the next step.
And now we're ready to kind of showcase
the power of a flake. So I'm going to go
ahead and close this machine here and
open up Nyx OS on a different machine.
All right. So, I have opened up a
separate Nyx machine that I've used
previously, and I'm going to show how
easy it is to reproduce the exact same
setup from that flake file we just
created. So, let's go ahead and log in
here. I'm going to start X on this. And
this looks like a Q tile setup I made a
while ago. Now, I'm going to open up a
terminal here. So, I've got Git
installed on this machine. So, if you
don't have Git installed, that's pretty
much the only thing you're going to need
to install is Git. But once you've got
Git installed, which is great. You can
do this pretty much from a terminal or a
TTY. You're going to go ahead and type
get clone https colon. This is my repo
here. github.com
nixos flakes by the way. We'll go ahead
and cd into nixos flakes by the way. And
looks like we've downloaded those files
successfully. So we'll go ahead and type
pseudo nixos rebuild switch. We'll pass
in that impure flag. Pass in the flake
argument and do a dot here. And now
we're setting up the system
configuration with the flake that was
just dropped in from that git
repository. Couple things you're going
to want to do is make sure that your
host name is either set correctly in the
flake or set correctly on your system.
And if you don't want to use the impure
flag, you can simply edit the
configuration file to point to the
hardware file. And you can just move
your hardware configuration file
directly into this directory. But for
now, I'm going to let this finish and I
will see you briefly. And there we go.
Looks like it rebooted our system for us
and we're ready to log right in. So, so
we do see that SDDDM greeting screen and
we can ensure that that's definitely
coming from that configuration file cuz
we didn't have any greeting screen on
the other machine. So, let's just type 1
2 3 cuz that was a password set. And
there we go. We're definitely on the
exact same system. Confirm that. Let's
type ghost. There's ghosty. We've got
ghosty. We've got Vim. What else did we
download? Looks like we installed Teal
Deer. Let's see if we've got that. Got
Teiel Deer. Vim. And there we go. We did
install XClip. So, we can run TLDDR on
XClip. Awesome. So, we just within 5
minutes cloned our repo, um, took the
flake, just loaded up a different
system, and now it's the exact same
system as the one before. So, we have
two systems reproducible within minutes.
And you guys can take this flake and do
the same exact thing on your own setup.
This is barely scratching the surface of
Flakes and the power of what you can do
with Flakes, but I did want to give you
guys a quick overview on the very
generic basic setup of it. There will be
a final part to this series that couples
home manager flakes and kind of more
stuff you can do with both of those and
how synergistic they are. So stay tuned
and we'll see a part four of this. But
yeah, this was the flakes tutorial. So
thanks so much for checking out the
video. If you have anything Linux
related or any other distributions you
want me to cover, just drop it in the
comment section and I'll put it in the
pipeline. And it wouldn't be a proper
video if I didn't end it with an
obligatory Neochetch.
[Music]
I do want to thank the producer of
today's tutorial. His name is I
Fanatical. Um, he dropped a $10 super
chat in the comment section of the DWM
video. Since this channel is just a
hobby channel for me, people like this
are really the producers of of the
content. So, I Fanatical, thanks so much
for producing this video. See you guys
next time.
