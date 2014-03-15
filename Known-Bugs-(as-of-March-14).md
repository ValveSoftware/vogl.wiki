I've corrected these issues internally - still testing them and will push the fixes out hopefully today (3/14) or tomorrow:

- vogl_gl_replayer::process_entrypoint_msg_print_detailed_context() - must add a NULL ptr check on m_pCur_gl_packet (we made some changes at the very latest minute to allow packets to be pushed into the replayer individually and we're still fixing some regressions)

- Assertions while snapshotting or restoring genned, but never used display lists

Also, genned but never used display lists are now properly serialized/deserialized.

- Just started testing the new GL code written over the previous few weeks on AMD for the first time - fixing the inevitable problems.

- Fixing core profile issues on g-truc samples (that somehow only cause issues on AMD only)
- Getting our regression test working on AMD (several fixes incoming), fixes for g-truc sample snapshotting on AMD

