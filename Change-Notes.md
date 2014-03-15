**3/14/14: Should be pushed to github tonight or tomorrow latest:**

- All changes to get Steam 10ft UI tracing/replaying are in:

PBO's used on various texture API's are now supported (both PIXEL_PACK and PIXEL_UNPACK buffers)
Snapshotting while buffers are mapped during replaying is now supported (but still not during tracing - that will take some more thought)

- vogl_gl_replayer::process_entrypoint_msg_print_detailed_context() - added a NULL ptr check on m_pCur_gl_packet (we made some changes at the very latest minute to allow packets to be pushed into the replayer individually and we're still fixing some regressions)

- Fixed asserts while snapshotting or restoring genned, but never used display lists

- Genned but never used display lists are now properly serialized/deserialized (discovered because apitrace doesn't support glXUseXFont(), and glxspheres uses this GLX API to fill in its display lists - so we would never see the glXUseXFont() calls)

- Tested all the new GL code written over the previous few weeks on AMD for the first time - fixed some core profile issues. 
The default framebuffer's front buffer and depth/stencil surfaces are failing to snapshot on fglrx. I don't know why; the same code works fine on NVidia. Still investigating, and I just started the ball rolling with AMD.

- Fixing core profile issues on g-truc samples - NV accepts some bad glGet's we were doing that AMD doesn't like.
gl-320-fbo-depth32 does not play back at all on AMD, so I've removed it from the regression test for now.
This test doesn't work on AMD when I run it directly either.

- Got our regression test suite to work on AMD (several fixes incoming)

- Adding darwinia traces to the regression test, so we get some coverage of display list replaying and snapshotting.

- Couple fixes for g-truc sample snapshotting on AMD



