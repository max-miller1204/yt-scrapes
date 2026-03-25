# This Program Will Make Your Nix Experience Comfy | NH The Nix Helper

- **Channel:** Vimjoyer
- **Published:** 2024-04-17
- **URL:** https://www.youtube.com/watch?v=DnA4xNTrrqY

---

## Transcript

If you're using NixOS, chances are there are several long Nix commands that you are running quite frequently. And while it is not a problem that you cannot fix with a bunch of simple shell aliases, I still want to show you a ready solution that will not only save you some time but also make your outputs more informative and your workflow overall more stylish.

So without further ado, introducing NH — because "yet another Nix helper" was too long to type. With NH, rebuilding your configuration can be done with a simple `nh os switch` command followed by a path to your flake directory. But of course typing this path every time will also get tedious over time, which is why it can also be defined with a FLAKE environment variable, which can be done in your configuration.nix file like this — meaning you don't even need to install any modules.

But note that session variables are only applied when you restart your session, so after making these changes you can do exactly that or simply restart your entire machine. Just like the regular NixOS rebuild command, if you don't specify the host in the command, NH will try to use machine's hostname to search for the correct configuration in your flake. So if you haven't already, make sure that the networking.hostName of your machine matches a key in your nixosConfigurations in the flake. In this example we can get rid of the -H flag because NH will already know exactly where to look for your configuration.

So the rebuild command is now shorter, but of course the benefits don't end here, because NH also integrates a bunch of tools that we are going to talk about in a minute. To first present you this beautiful output monitor showing packages and their dependencies being built in real time, and then to diff the current and newly built configuration — letting you know which packages were added, removed, or upgraded — making updating your system much less painful.

Here are the commands that you will probably use the most, which from first to last will: rebuild your system and activate the configuration; rebuild the system but only activate the configuration after we reboot; and finally rebuild the configuration but only activate it once without adding a boot entry so you can test some changes.

All of these work exactly as you would expect them to and they also come with some useful flags like `--dry` to only print the actions without performing them, `--update` to also update the flake before rebuilding, `--ask` to ask for confirmation after the rebuilding process is finished so your services don't suddenly restart and scare you, and a `-s` flag to select a specialization.

I don't think we have ever talked about specializations on this channel before, so to give you a brief idea of what they do — here is a small example configuration.nix file containing two specializations defining two slightly different variants of your configuration. Any options defined inside the specializations will override the options from your base configuration but also inherit those not explicitly defined inside. Meaning that here we have a configuration.nix that installs a production version of NVIDIA drivers and two variants of the system that install beta or stable drivers instead. After every rebuild you will now get three new entries in your bootloader instead of one, giving you quick access to three slightly different variants of your system.

Now returning to the topic of the video, NH is capable of detecting the current running specialization to select the correct activation script. However because NixOS does not store the specialization names anywhere by default, we want to actually put them into a /etc/specialisation file like this — making sure that the text matches the name of the spec. This simple step will make working with specializations quite a bit more pleasant.

Other notable features of NH include the ability to rebuild your standalone Home Manager configuration with an `nh home switch` command, which works similarly to the OS rebuild command and takes pretty much the same flags.

An `nh search` command that lets you search for Nix packages just like on the search.nixos.org website.

And my favorite — `nh clean` command that lets you clean unwanted generations and packages. Combined with the `--dry` flag that we talked about previously, it will also let you know which generations will get garbage collected — making sure that you never accidentally remove a generation that you still rely on.

Now finally, remember how in the beginning of the video I told you that NH integrates a bunch of tools to produce those colorful outputs? Well these tools are called nix-output-monitor and nvd. And the reason I'm telling you about them is because we can also use them separately to further improve our Nix experience.

The first one of them, nix-output-monitor, acts as a drop-in replacement for the Nix binary — meaning you can use it to run your regular `nix build`, `nix shell`, or `nix develop` commands except it will give you this beautiful colorful output. I honestly miss the funny pacman animation I had on Arch, and now on NixOS we can also finally have something nice to stare at while you are building some packages or upgrading your system.

The second program is called nvd, and in NH it is responsible for showing you the difference between two NixOS versions after you rebuild your system. By installing it separately we can diff any two Nix store paths, letting us know which packages were added, removed, or upgraded. With this bash expansion syntax we can easily diff any two system generations, like 70 and 71 in this example — which is pretty useful.
