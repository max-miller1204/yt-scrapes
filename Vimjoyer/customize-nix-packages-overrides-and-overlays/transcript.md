# Customize Nix Packages | Overrides & Overlays

- **Channel:** Vimjoyer
- **Published:** 2024-07-26
- **URL:** https://www.youtube.com/watch?v=jHb7Pe7x1ZY

---

## Transcript

The Nix ecosystem is all about packages and if you've ever been on Nix Discourse or the official wiki, you've undoubtedly encountered these two words: overrides and overlays, which presumably allow you to customize packages and even extend entire nixpkgs itself. But the question is, why would you ever want to use them or more importantly, how would you use them? And so in this video, I'll answer these and many more overlay and override questions.

Starting with override, or more specifically `.override` and `.overrideAttrs`, because both of these are actually two distinct functions that do completely different things. If we take a look at some random package in nixpkgs, it will most likely be defined in a following way: a function with a single parameter containing all dependencies at the top and a builder function, most commonly `mkDerivation`, that takes a set containing package dependencies and instructions on how to build it.

The reason a function with dependencies is used is because it allows us to decouple any package from nixpkgs and use it on its own, provided that we have dependencies to pass to it. But of course no sane person would actually go and package every dependency on their own, because at that point they'd be creating another nixpkgs, which is exactly why we can use the `nixpkgs.callPackage` function. It comes from nixpkgs itself and allows us to pass all requested dependencies from nixpkgs to such function. It also lets us override them within the set right there.

You'll also notice that aside from general dependencies, some packages will come with predefined arguments of some boolean or string type which can be easily overridden to influence the package, like enabling wayland support or X11 support.

But let's be honest, unless you are working with your own packages, most of your packages are going to come to you in the usual `pkgs.packageName` form. And to override arguments passed to these, we can simply use the `.override` function. The parameter passed to the override function can also be a function itself, which allows us to access the original arguments in case we want to modify them directly.

Now overriding the arguments is cool, but what if some package simply does not expose any arguments that you might need or even straight up misses some functionality that can be achieved by building it in a different way? Well, in that case, most builder functions allow us to use the `.overrideAttrs` function, which unlike regular override, overrides the set passed to the builder function itself. This can be particularly useful if you want to add some build dependencies, include additional build command arguments, or even completely replace the source code, meaning you don't have to manually maintain any forks and the packages you override this way will still receive all the updates in case the build process changes for the original package.

For example, rofi and rofi-wayland: the regular rofi package only works on X11 and has quite a big derivation with many build steps and dependencies. But the rofi-wayland package uses `.overrideAttrs` of the original to only change a couple of attributes and keep everything else. Its src attribute is replaced with a fork that contains some wayland patches and new wayland dependencies in the build inputs.

But beware that customizing packages this way will technically give you a completely different package, meaning that packages that have to be compiled from source may take longer time to build and won't benefit from nixpkgs binary cache.

All right, so we now know how to customize packages, but let's learn how we can customize entire nixpkgs. And to do it we are going to use overlays, which true to their name allow us to overlay functions over the original nixpkgs to change the packages and functions within it.

Every nixpkgs overlay consists of a two parameter function that returns a set, where the first parameter is conventionally called `final` and the second one is called `prev` for previous. The `final` parameter is nixpkgs that you get after modifying your previous nixpkgs with your overlay. And the set it returns is basically your nixpkgs content. So if we were to add some attribute like `myCoolAttribute = 5`, we would later be able to access it from the resulting nixpkgs instance.

This of course means we can use this set to override packages contained in nixpkgs. To reference the previous version, use `prev` where it is still not overridden. To reference the final overlaid result, use `final`.

It is also possible to override nested attributes like ones located in lib, nodePackages or vimPlugins, but to do it without throwing out the entire scope, we can use the special `overrideScope` function.

And now let's finally apply overlays to NixOS or Home Manager — and doing it is actually extremely simple because all it takes is adding them to the `nixpkgs.overlays` option. This will apply the overlays to your primary nixpkgs instance so you'll find your changes in the `pkgs` parameter of every module, allowing you to extend packages however you like and then access your changes from any module.

Thanks for watching and I'll see you in the next one.
