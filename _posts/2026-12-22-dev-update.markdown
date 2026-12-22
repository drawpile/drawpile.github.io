---
layout: drawpile_post
title: "Dev Update: Week 50 to 52 of 2026"
date: 2026-12-22 00:00:00 +0100
category: "devblog"
tag: "@askmeaboutloom"
---

The last few weeks have been busy with holidays, but I managed to finish off quite a few new features: local undos and redos, a crop tool, transform parameters and adding the CleanEdge pixel art transform interpolation mode.

Everything here is available [in the alpha release](https://github.com/drawpile/Drawpile/releases/tag/continuous){:target="_blank"}.

## Latency-Free Undo and Redo

Undos and redos now execute locally first instead of waiting for a round-trip to the server. If you have high latency, this should make things feel faster. You may run into conflicts with other users that cause the actions to be rolled back and then applied again, but in practice that still feels better than having to wait for these operations to execute at all.

As mentioned [in the last blog post](https://docs.drawpile.net/devblog/2026/11/29/dev-update){:target="_blank"}, there's plans to give some additional visual feedbacks for pending undo/redo operations and tell you when another user interferes with them, since otherwise it might look like Drawpile is "glitching" when it's really just handling a conflict.

The biggest part of this was the testing. I built a whole little language to define test cases, which makes it possible to easily generate random test cases, which managed to shake out plenty of problems, including some pre-existing desync issues. At this point, even after running them for a few hours they don't manage to find any further issues and I haven't noticed anything from a few weeks of manual testing either. If you run into issues or desync with this regardless, it'd be great to report them.

## Crop (and More) Tool

There is now a "crop" tool, although it does more things than that to make it useful in a collaborative environment. Obviously you can crop the canvas with it, which opens the resize dialog first to make sure that one misclick doesn't interrupt everybody else. Cropping layers is also supported, which is basically the same as making a selection, then inverting and clearing it.

You can use it to make precise selections, acting similar to GIMP's rectangle selection tool. It also lets you immediately export the cropped area, play the animation on the cropped area (or set the flipbook's crop if it's already open) and make a timelapse of that.

By default, the tool will ask you what you want to do when you hit enter or double-click, but you can also choose a different default action. Various other actions that apply to selections also apply to the crop tool, for example copying, filling etc. So you don't have to create a selection first to execute these.

The tool settings let you type in positions and sizes for your crop area. You can also pick from different crop guides as well as set the color and alpha of the shaded outside area. Setting it to be fully transparent disables it.

For extra convenience, you can resume the previous crop, turn the current selection to a crop and crop the current layer bounds. If you enable centering and constraining or hold the relevant keys (Alt + Shift by default), you can quickly add a border around an image and export it.

You can also copy and paste the crop parameters. They're just text, so if you copy this `100,200 1920x1080` and paste it into Drawpile, it will switch to the crop tool and select that area for you.

Various parts of this were suggested by Bluestrings and Tyson Tan.

<video controls>
  <source src="{{ "/assets/vid/2026-12-22_crop.mp4" | relative_url }}" type="video/mp4"/>
</video>

## Transform Parameters

The transform tool now has a new "Values" tab where you can directly enter transform parameters for position, rotation, scale and the pivot position. Scale is probably the most relevant one here, since it lets you precisely scale images. Since that's what people have been asking for, keeping the aspect ratio is enabled by default.

It tries to have those values be consistent and make sense, but depending on how much you use the distort mode to apply perspective transformations, the values might stop making sense. I mean, they make mathematical sense, but they might not be what you'd intuitively expect them to be.

This was suggested by Bluestrings, dAVePAGE, Hermanni and mauv. I feel like there were more though, sorry if I missed you in my search.

<video controls>
  <source src="{{ "/assets/vid/2026-12-22_arrange.mp4" | relative_url }}" type="video/mp4"/>
</video>

## CleanEdge Pixel Art Interpolation

You can now choose [torcado's CleanEdge](https://torcado.com/cleanEdge/){:target="_blank"} as one of the transform tools's sampling options. It does a pretty good job at scaling and particularly rotating pixel art. It also works well for single-pixel binary lines without eating into them.

The option comes with a line width parameter, which controls how much it carves into or doubles-up pixel lines.

The image here is an example made by torcado, available on the website above. This was suggested [by ramskulls on the Krita-Artists forum](https://krita-artists.org/t/cleanedge-for-pixel-art-rotation-upscaling/56466){:target="_blank"}.

<video controls>
  <source src="{{ "/assets/vid/2026-12-22_cleanedge.mp4" | relative_url }}" type="video/mp4"/>
</video>

## Minor Additions and Bugfixes

When rendering an animation through ffmpeg, Drawpile now flushes the output buffers properly. For some reason Qt's process abstraction only ever flushes 4K at a time, so those buffers could fill up and run you out of memory. This was not an issue with libav, Windows Media Foundation or the Android Media Encoder.

The flipbook now opens on the selected timeline frame range if it's sufficiently contiguous. This was suggested by Ben.

On systems with inaccurate timers, the flipbook should now play back animations with a more accurate framerate. I don't actually have a device where this is happens in practice so I can't really test it, but from artificial testing it seems to work now. This was reported by Saphiros.

You can now transform and clear layers even if they're not visible in the current animation frame. Previously you had to switch to normal view first to transform a bunch of them.

The Binary transform option now lets you change its threshold. Depending on your line thickness and what kind of transformation you're doing, this can help prevent breakup or thickening of lines.

Some cases where your local canvas could desynchronize from reality are fixed now.
