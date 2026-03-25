# Locate Nix Packages Like A Pro | Search All Packages for All Files with nix-index

- **Channel:** Vimjoyer
- **Published:** 2026-03-11
- **URL:** https://www.youtube.com/watch?v=JvKCvDRPk5Y

---

## Transcript

There are more than 120,000 packages in Nix packages. And with each package having its very own file tree with various files, searching for a specific file in a behemoth that is Nix packages can feel like looking for a needle in a haystack. Because without prior knowledge, how are you supposed to figure out that lspci command comes from the PCI utils package or that libssl.so is located in the OpenSSL package?

Well, in these specific cases, you'd certainly know where to begin looking as an experienced Linux user, but there has to be a better way still. And fortunately for us, there is one Nix community project that can help us out. It is called Nix Index and it allows us to index every single package from Nix packages binary caches and then search for a specific file in all Nix packages packages at once.

To use it, you could install it and run the indexing process yourself, but that would take about 10 minutes and you would have to rerun it every now and then to reflect the Nix packages changes. So instead, it's much more convenient to use the pre-generated database provided by the Nix Index Database repo. It comes in a form of a NixOS/Home Manager module. Meaning to use it, all you have to do is go to your NixOS Flake, add an input, pass it to the outputs, and add the module to your configuration. No need to enable any options or install Nix Index itself. It will be added to your packages automatically.

And afterwards, you can use the nix-locate command to search for any files produced by any packages. It can search for files by name, by path, by absolute path within a package, by file type, and even use regular expressions. Safe to assume no file will hide from you with it.

And now for a bonus tip. To combine the process of searching for executables and then running them, you can use another Nix community project called comma, which is basically just a nix-locate wrapper that looks for an executable and runs it for you. Simply enable it with this option within your Nix configuration. And now you can run any commands from any Nix packages packages by simply prepending them with a comma regardless of whether the package is installed on your machine or not. And if the executable is found in several packages, it will let you choose one of them with an FZF like interface. Pretty convenient, right?
