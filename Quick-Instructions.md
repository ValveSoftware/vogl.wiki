WORK IN PROGRESS

* Full-stream tracing using libvogltrace32/64.so:
First, make sure you have the right build of vogl. If your app is 32-bit, you need to build the 32-bit version of vogl, etc. You won't get a good error (in Linux) if you mess this up, so use something like objdump, nm, etc. if you're not sure.

Here's a really simple example bash script that'll trace the specified command line:

`#!/bin/bash`
`export VOGL_CMD_LINE="--vogl_debug --vogl_dump_stats --vogl_tracefile trace.bin --vogl_pause"`
`export LD_PRELOAD=/home/richg/dev/vogl_build/bin/libvogltrace32.so`
`$*`

Example usage:
`trace.sh ~/dev/vogl_build/bin/glxspheres32 `

If this works libvogltrace will wait for a keypress very early during initialization and then start full-stream tracing to "trace.bin".

* Basic replay of this trace:
`/home/richg/dev/vogl_build/bin/voglreplay32 trace`

Force debug contexts:
`voglreplay32 trace --force_debug_context`

Highest performance playback speed (no glGetErrors(), no divergence checks):
`voglreplay32 trace --benchmark`

* To losslessly dump the trace to JSON and directly play it back:
`mkdir dump`
`voglreplay32 trace --dump dump/jdump`
`voglreplay32 dump/jdump`

- Read a JSON trace and compile it back to a single file binary trace file:

`voglreplay32 --parse dump/jdump newtrace.bin`

- To trim any type of trace (full-stream or an already trimmed trace) to a new trace:
voglreplay32 newtrace.bin --trim_file trimmed.bin --trim_len 2 --trim_frame 10

- To play back a trace endlessly (especially useful for trimmed traces):
voglreplay32 trimmed.bin --endless

- To play back a trace in basic "interactive" mode (there will be no keyframes so seeking will be slow):
voglreplay32 trace -interactive

Hit space to pause, s for slow mode, left/right arrows while paused to seek (ctrl, shift, alt + left/right seek further) - see the voglreplay help text for more keys.

Note: The replay will flicker while paused on a single frame because we now restore the frontbuffer during a snapshot restore, play the frame back, then swap and rewind (which changes the frontbuffer again). we'll be adding a low-level flag to disable restoring the front buffer.

- Now let's make a single frame trace while tracing:

`# single_frame_tracing.sh`
`#!/bin/bash`
`export VOGL_CMD_LINE="--vogl_debug --vogl_dump_stats --vogl_tracepath ./ --vogl_pause"`
`export LD_PRELOAD=/home/richg/dev/vogl_build/bin/libvogltrace32.so`
`$*`

Now launch your app using this script, which uses "--vogl_tracepath X" vs. "--vogl_tracefile X". The tracer will monitor the current and trace directories for a file named "__trigger_capture__". Once it sees this file it'll capture the *next* frame to a trace file to the trace file.

Optionally, the first line of this file can specify the # of frames to capture ("all" = all remaining frames, or until the file named "__stop_capture__" is detected). The optional 2nd line can contain the base filename of the resulting trace file.






