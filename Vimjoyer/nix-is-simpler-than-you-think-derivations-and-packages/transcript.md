# Nix is Simpler Than You Think | Derivations & Packages

- **Channel:** Vimjoyer
- **Published:** 2026-03-02
- **URL:** https://www.youtube.com/watch?v=GBTTVrmqkfE

---

## Transcript

The Nix ecosystem is truly massive. With everything from reproducible development shells to entire operating system configurations, it is easy to forget one thing. No matter how complex the projects around it seem, behind all this magic stands one little program that simply builds packages. So, understanding how packages work in Nix is not just useful, but straight up fundamental to understanding the entire ecosystem built around it. And so in this video we will learn everything you need to know about packages in Nix.

Starting with derivations. Because unlike most package managers which more often than not just produce packages by running some code directly, Nix introduces a clear boundary between your code and the packages that eventually get built. That boundary is the derivation. Basically a compiled build recipe of a package. It doesn't have any conditional logic. It just knows what it's building, how to build it, and exactly which other derivations it depends on. In true Nix fashion, it's like a pure function. Same inputs, same output every single time.

But why do we even need this middleman? Well, it's all because your Nix code does not work with a single derivation. It orchestrates dozens of them. Derivations depending on other derivations, sometimes different, sometimes identical. And the job of Nix is to take your code, reduce it down to a tree of derivations, and then either build them into packages or reuse the packages that were already built previously.

Only made possible thanks to the real hero of the story, the Nix store. Located at /nix/store on most machines, it is a directory where every single package built with Nix ends up. Here, every package lives within its very own isolated environment with its very own directory named after the derivation hash, the name, and usually the version too. And this is a very important piece of a puzzle because this is exactly what allows Nix to reuse packages and dependencies.

Take a look at these two lines of Nix code. They may look different to a human eye or to some simple parser, but if the derivations produced by the code are the same, their hashes will match and Nix will know to simply reuse the package from the Nix store instead of building it again. Not only giving Nix that magical ability to spin up endless NixOS generations without wasting any extra space on duplicate packages, but also turning Nix into a hybrid beast, a source-based package manager that acts like a binary one.

Because in practice, instead of building a package from a certain derivation right away, Nix will actually first go to the official cache, basically just a remote computer with its own Nix store, and ask it if it has already built a derivation with a certain hash. And if that is the case, simply download it from there, skipping the expensive compilation step on your end completely, which in turn gives Nix yet another superpower, the ability to override the packages.

A package taken from Nix packages, for example, will always produce the same hash as the equivalent package on the cache server. But since you always have full access to the source code of every single derivation, you can always just modify any part of its build process, be it by editing the source code directly or using the convenient override attributes feature, causing the derivation hash to change and forcing Nix to build it from source like any other derivation with a new hash, all without any extra work on your end.

And fun fact, this also explains why if you try to run or build a broken package, Nix will try to compile it from scratch. It's all because the derivation failed to produce a package on the cache server, making Nix think it's some sort of custom or overridden package.

But enough about the theory. How do we write our own derivations? The most primitive way is to use the built-in derivation function. It is very simple. It takes a single set argument containing the name of the package, the builder executable that Nix will use to build the package, the list of CLI arguments passed to this builder, and the intended system architecture. See for yourself. Create a file with this content and use the bash builder to create a simple file with hello world. The `$out` variable here is the path to the only place in the Nix store where we will have write permissions during the build process. It's the same place where the package will end up in the end. Then run the `nix build` command and Nix will evaluate the derivation, build the package and create a symlink called result in your current directory pointing to that package location in the Nix store.

But the built-in derivation function is so primitive, you likely won't ever use it in practice. Because instead, Nix packages offers a bunch of general and specialized functions that extend the derivation function for specific use cases. Fun fact, the `nixosSystem` and `mkShell` functions are also just functions that simply build packages. So everything said in this video also applies to them.

But the most general of them is the almighty `stdenv.mkDerivation` function. It behaves similarly to the built-in derivation function, but additionally introduces a lot of convenient attributes to make our life easier like `src` the provided source code reference, `buildInputs` for runtime dependencies, `nativeBuildInputs` for tools needed only during the build process, different phases like unpack phase, build phase or install phase, and a lot more. In fact, this function is so general purpose, most other builder functions like `buildRustPackage` or `buildNpmPackage` simply extend it with language specific features.

And now for the final section, customizing packages. Remember how I mentioned the override attributes earlier? This function is automatically added to almost every package created by Nix Packages builders. Think of it as your back door into the build recipe. We can use it to swap out the source code, replace the build inputs, or even grab the original attributes to extend them instead of overriding them completely. Basically, if there is an attribute inside the builder set, override attributes can customize it.

But what if we want to change the ingredients and not the logic? This is where the parameter set at the top comes into play. It basically lists all the external things needed to build the package, be it other functions, other packages, or even build flags, allowing us to override them through a similarly named `.override` function. It is incredibly powerful because a package might use a specific dependency multiple times throughout the build process. So instead of hunting down every reference and manually patching the logic with override attributes, you can just use the override function to swap the ingredient once, just like if you were changing a function argument.

You can also make your own packages overridable by simply requesting any Nix packages dependencies at the top and then calling the `callPackage` function passing it the path to your package file.

There is of course a lot more to packaging with Nix but I hope this gives you a solid foundation. Thanks for watching and I'll see you in the next one.
