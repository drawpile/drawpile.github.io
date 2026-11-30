---
layout: drawpile_post
title: "Dev Update: Week 46 to 49 of 2026"
date: 2026-11-30 00:00:00 +0100
category: "devblog"
tag: "@askmeaboutloom"
---

The last few weeks were pretty busy for me, but I've also done a bunch of optimization and bugfixing work. That work is not done yet, but it's getting there and should make some future features like textures brushes work at an acceptable speed.

## Work in Progress Lagless Undo

Undos and redos in Drawpile can take a long time to execute if you have a high latency to the server, since unlike other drawing commands they don't get executed locally first. The reason being that it's very complicated to have the undo rollback inside of the rollback netcode, but I actually had an idea how to solve that and started some work on it.

I spent some time writing a test system that allows writing tests to exercise the netcode pretty easily by running a remote path and a local path, then comparing the results. It's also possible to randomly generate these tests. This already found a bugs in the code that could cause desync, which are now fixed in a branch, but not merged into the mainline yet.

The local undo and redo are implemented as well and from my testing they *seem* to work. Well, at least the end result is correct and in sync, I don't have tests that check the intermediate local state yet, there may still be wrongness there. I have some ideas on how to extend the test system in that regard though that I think would catch these potential problems.

However, that opens up a new can of worms: if you have high latency, you might undo something locally successfully and then when it actually comes back from the server, it turns out somebody else did a bunch of undos and surprise your undos are beyond the limit and now they get rolled back. While that's probably somewhat rare, it *really* needs some kind of feedback, otherwise it would just look like the application glitching out on you. My current idea is to show an on-canvas message with how many undos/redos you have still in flight and if something unexpected happens you get a message telling you that there was a conflict. It might even make sense to delay *sending* of additional commands until the undos and redos have gone through, since it may be better to be reverted to an earlier state than putting whatever you drew afterwards on top of something that wasn't undone.

Since this would make Drawpile much more usable for people who are far away from each other or have bad internet, I'll try to get this into the next version of the program. This definitely needs testing though, it definitely has a chance that my idea doesn't work after all, so I wouldn't be too optimistic about it yet.

## Work in Progress GPU-Based Brushes

This is currently very experimental and probably doesn't work anywhere except on Linux, but I've implemented GPU-based painting for brushes. The main impetus here is that I'd like to add more advanced brushes with textured tips and whatnot, but doing all that work on a single CPU core would be slow. All the while even phones have a pixel crunching chip inside them that could do that work in a fraction of the time. And even on devices that don't have a dedicated graphics card, their internal pixel crunching interfaces are still way faster than doing it on the CPU path.

The big problem here is latency: pushing pixels to the GPU is kind of slow, reading pixels back to it is even slower. However, since Drawpile batches brush strokes, the latency actually turns out not to be too bad. With multiple people drawing on different layers simultaneously, they can even be processed with some degree of parallelization.

On top of that, it would also theoretically be possible to make the readback of pixels *asynchronous*. Really, only if something actually wants to read those pixels do they need to be available, in the meantime the program can keep doing other stuff. This would even be applicable to the CPU path if the brush processing were moved to a different thread, since then the other cores can keep crunching away at the brush stroke while the paint thread works on other things. This isn't implemented currently though and is pretty complicated.

A significant problem here is smudging. If synchronized smudging is enabled, the brush engine has to wait for the paint engine to finish painting before it can pick up the color from the layer and produce more dabs. Brushes that smudge at a high rate basically draw a single dab and then want to read it back, which is already kind of slow if done on the CPU, but even slower on the GPU that has to contend with latency. I *think* this could be solved by moving the smudging business to the paint thread instead, since changing the color of the stroke is really an unrelated process to where the dabs are placed. So the brush engine could just keep producing commands for the paint thread with extra instructions for smudging, which would then produce the actual commands to send over the network with the final colors. Downside of course is that that's a pretty complicated endeavor as well and requires tearing apart the MyPaint engine pretty thoroughly.

The GPU-based painting will almost certainly **not** make it into the next version, but I'll try to clean up the mess it currently is and put it into the mainline code in a disabled state. It could be something that other people can work on, even chipping away at it to make it support more devices or something would be valuable. It'd also be worth exploring some other stuff, like changing the pixel format to use 16 bit floats instead of of 15 bit integers, which takes the same amount of RAM, but would be more compatible with both GPUs and vector isntructions on CPUs. I'd also kind of suspect it would be faster, but obviously haven't tried it yet. It'd also be less precise, but still 1024 times more precise than the colors you can actually see, so it should be plenty for blending to be smooth.

Below you can see the difference in a very pathological case, a ginormous pigment blending brush across the entire canvas. For smaller brushes or less complex brushes, the speed difference is less noticeable. For brushes that smudge at a high frequency, the GPU path is noticeably slower because of latency.

For people interested in techy details: this currently just runs on OpenGL 4.6 using 16 bit integer textures to directly dump the pixels into. The fragment shader converts that to regular unpremultiplied float colors, does the blending and converts it back. It would be much more compatible if it used half float textures instead. It's not terribly exciting stuff GPU-wise, so it should be fine to just run it through ANGLE, but it probably also wouldn't be hard to make it work with SPIR-V on DirectX, Metal, Vulkan or maybe even Qt's QRhi stuff. The code currently uses texture barriers between dabs because that's what my GPU supports, but it would presumably need a switch to use framebuffer fetch instead for GPUs that roll differently. Not too sure how this is going to work in the browser, since it can only do WebGL calls on the main thread. My previous experience is that calling out to the main thread via Emscripten's functions for that purpose works fine without undue delay, but I was only doing that from one thread at a time.

<video controls>
  <source src="{{ "/assets/vid/2026-11-30_glbrush.mp4" | relative_url }}" type="video/mp4"/>
</video>

## Minor Additions and Bugfixes

The S and V color sliders now use percentages instead of 8 bit values. This was contributed by resttime [on GitHub](https://github.com/drawpile/Drawpile/pull/1604){:target="_blank"}.

The zoom tool can now be switched between vertical and horizontal drag. The latter is the default now, since it seems like more programs use that, weirdly enough. This was suggested by AgraFL [on Discord](https://drawpile.net/discord/){:target="_blank"}.

You can now toggle title bars on individual docks via the menu on the top-right. This is meant mainly for people who have docks perpetually floating and want to drag them around regularly without having to constantly switch into and out of arrange mode. This was suggested by olly/bnyu [on Discord](https://drawpile.net/discord/){:target="_blank"}.

For devices where it matters, you can now re-enable the Android system cursor behavior for styluses and touch. Most devices just hide the cursor and on several others the cursors are just broken, but there seem to be a few where it works okay and is a valid option.

There are now toggle actions for layer inherit alpha and clipping so that you can assign them to keyboard shortcuts. Previously they only set them one way and you had to have another shortcut bound to return them to the regular blend alpha state. This was suggested by mauv [on Discord](https://drawpile.net/discord/){:target="_blank"}.

Drawpile now works again on Windows 7. Previously it failed because `GetSystemTimePreciseAsFileTime` was accessed directly, now it gets loaded dynamically and Drawpile will fall back to the non-precise version if it's unavailable. This was reported by dAVePAGE.
