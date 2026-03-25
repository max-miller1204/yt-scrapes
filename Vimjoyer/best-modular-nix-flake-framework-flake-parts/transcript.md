# Best Modular Nix Flake Framework | Break Your Flake Into Parts

- **Channel:** Vimjoyer
- **Published:** 2025-10-07
- **URL:** https://www.youtube.com/watch?v=kvprcW6QMIE

---

## Transcript

If you have ever looked at other people's NixOS configurations or just any flakes in general, you have undoubtedly stumbled upon flake-parts. A modular flake framework powering flakes of some of the coolest members of the Nix community. Some find it irreplaceable, some unnecessary, and many just don't understand what it does at all. And so, in this video, we will take a closer look at how it works.

But before we begin, I must say that to understand flake-parts, you very much do need to have a basic understanding of flakes. So if you don't know what flake inputs and outputs are, check out this video linked in the description.

So without further ado, let's begin starting with the official definition which states that flake-parts provides the options that represent standard flake attributes and establishes a way of working with system. A bit too technical. We'll get back to it in a moment. And then there's also this example flake with some crazy structure. So why would you want this instead of writing a normal flake?

I think the best way to understand it is by coming up with an example ourselves. So here we have a super basic Nix flake which exposes a package for 64-bit Linux systems and also a development shell with this same package. Pretty standard situation. But now let's say we wanted to extend our flake to also support other major system architectures. We are of course not going to duplicate each attribute manually. So instead, we could either, god forbid, use flake-utils, or come up with our own custom logic. Both of which will do the trick for smaller flakes, but will not scale well, leading to the oh so common pattern where a flake goes on to grow into several files with each file having its own architecture, usually resulting in a ton of custom hard-to-read glue logic just to connect all of them together, passing around self and inputs, turning the flake into a monolithic mess.

So instead of this, what if we could just modularize our outputs and turn some or even all the files into self-contained outputs modules — modules readable without extra context, modules with easy access to each other, parts of your flake, if you will.

To do it, we will start with a plain flake where we include flake-parts in the inputs, pass it to the outputs, and call the main library function mkFlake, passing it a set with our inputs and our very first module. This is basically how flake-parts boilerplate looks. So feel free to reuse it for any new projects.

And now following the regular flake-parts structure, let's include our supported systems in the systems attribute and then add a perSystem attribute which is responsible for system specific outputs. Here we can include our package. In the end, it will be exposed for each system just like in a normal flake. And also our shell. To pass the package to the shell, we can simply use the self' (self-prime) parameter from the perSystem function, which acts just like flake's regular self, but with system pre-selected, allowing us to get the package from our flake in a clean declarative way.

As you can see, we have just rewritten our flake from the beginning of the video with flake-parts. But this was only the first step because now we can actually modularize it. And to do it, just like with NixOS or Home Manager modules, all we have to do is add the imports attribute, move our perSystem packages and shells into separate files, and include them in the imports, separating concerns of every file while keeping them readable without any extra context. Every file is just little outputs. You open it and immediately understand what it does.

And for an even better example, let's also try to expose a NixOS configuration. Create another module. Add it to the flake imports. And now NixOS configurations do not live in a system specific attribute. So we will put ours in flake instead of perSystem. In the end, this attribute will expose everything at the top level of the outputs. And since the nixosSystem function comes from Nix packages, we will also request inputs in the parameter set at the top. So we can access Nix packages from there. Notice how this also makes our module look a lot like your average NixOS module.

But the structure is of course not the only similarity because just like NixOS, flake-parts also comes with its own set of options. And what are these options? Well, we have actually already used some of them throughout this video. And that is because flake-parts explicitly defines all standard flake outputs as options. Your shells are options. Your packages are options and all your NixOS configurations and modules are all options — making them type safe. Bringing NixOS-like error messages to your flakes and also allowing automatic merging of these options from different modules. Meaning just like NixOS will merge environment.systemPackages options defined in two different modules, flake-parts will merge two whole NixOS modules with the same name from two different flake-parts modules. All of this is what "options that represent standard flake attributes" in the definition refers to.

But there is of course a lot more to it because you can also define your own options as well as import modules extending flake-parts with options for home manager, devenv, and dozens of other Nix projects. So I highly encourage you to try out flake-parts because I promise it all makes a lot more sense once you try it out yourself.

Thanks for watching and I'll see you in the next one.
