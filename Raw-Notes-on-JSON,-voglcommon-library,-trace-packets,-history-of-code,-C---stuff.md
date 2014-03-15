_Note: This is a historical document with some useful info, written by RG for internal consumption back when vogl didn't have a name yet. Substitute "gli" for all instances of "vogl":_

## JSON Support

I've put a lot of effort into supporting JSON in this project. Feel free to poke around them as the data that lives there is all the trace data that the replayer and GL state restorer use during replay (i.e. nothing is hidden and it's a lossless conversion to JSON). I spent a few man weeks back in late '11 writing several JSON classes (one was 2-3x faster than the fastest available open source parser, rapidjson). I'm currently using my slower, but more capable set of classes. I spent a ton of time on XML and custom binary XML stuff back in the day at MS on a X360 game, so I'm a big fan of formats like this.

I've historically had some issues with compatibility with JSON tools such as "jq" because my stuff allowed duplicate keys in objects, but I believe I've fixed all of that (and I've added code to detect these cases).
Note when the serializer gets stuck and can't losslessly encode a double as a JSON double data type it'll resort to encoding the value as a hex string (always beginning with "0x"). Also, when it can't convert what is supposed to be a GLenum back to a string it'll also resort to a hex value.

## glicommon lib

I've got a lot of C/C++ utility routines that either give access to, or help with the following common GL tasks. Much of this lives in the glicommon lib which is used by the tracer and glireplay:

* Take a GL enum (pname) and convert it to a string, optionally given a function or category hint (because GL_NO_ERROR, GL_NONE, and GL_ZERO are both 0 for example)
* Take a GL enum string and convert it to a value
* Given a pname (a GL enum), retrieve the # of parameter array elements associated with the enum (this table was originally from apitrace, then I heavily fixed it, still ongoing)
* I have various arrays and helpers with info about every GL/GLX function: return value type/namespace, param type/namespace, whether or not the NVidia driver exported the func (or if you must get it via GetProcAddress), etc.
* There are around 125 GL types ("ctypes"), I have helpers that can give you their names, whether or not they are pointers, whether or not they are unsigned/signed/float/etc.
* Lots of helpers to determine the array sizes of GL textures, images, etc.
* Lots of internal texture format related helpers

Note the 64-bit replayer can play back traces made in a 32-bit process, and vice versa. Trace pointers are always represented as 64-bit uint's internally.

## gligen tool

The C++ tool "gligen" scans the old official GL spec and enum files and spits out all the .inc files needed by the interceptor and the glicommon lib to get this info. In a minor fit of madness I also hacked up a custom parser for glapi.py (from apitrace) to get key GL function return and parameter namespace info that was unavailable anywhere else. I also use a set of Python scripts that scrape opengl.org for GL API info, which is compiled into a huge XML file which gligen loads. I don't use this XML file to drive my stuff (none of the info in there affects what gets output in the .inc files), but I do cross reference everything in there against everything else to check for correctness. The files which drive gligen currently live in bin/glspec. gligen must be ran from this directory.

## Binary trace packets:

libglitrace.so only outputs binary traces. Everything in the the trace file is organized into simple packets, and the packets are always just appended to the end of the file just like it was a network stream. Each packet starts with a simple header containing an ID and the packet's full size. The file format consists of a tiny "start of file" (SOF) header packet. Most importantly, this packet sends down the process's pointer size. Almost all following packets are "GL entrypoint" packets, and the trace should usually be terminated by a final EOF packet. Immediately following this header are 3 glInternalTraceCommandRAD() packets which are currently used for debugging. These guys describe every GL function and data type (ctype) that the tracer knew about. I plan on merging the SOF and these trace command packets into a single packet of some sort soon, which will simplify some code in several places.
Anyway, after the initial intro packets there is a raw dump of every GL call made by the app. Nothing is filtered, transposed, deleted or expanded (unlike apitrace which uses the trace file more as a flexible instruction stream for its replayer). The trace is a recording of every GL call made by the app. The trace file write is mutexed, so if the app uses multiple contexts on different threads it's possible to see the trace flip flop between threads/contexts. Each GLX/GL entrypoint packet contains:

* The index of the GL call, the GL call counter, the context that made the call, etc.
* The return value (up to a uint64)
* The parameter values (up to a uint64)
* There's a blob of data in the packet containing any referred to return or param arrays, which are copied from client memory verbatim. Note the tracer only follows parameter pointers once, i.e. it can't automatically serialize complex data structures containing pointers to pointers. There are very few GL data structs this complex, so manually coding these exceptional cases works fine.
* Finally, there's an optional "name value map" data structure that appears in more complex GL calls. The tracer can put anything it wants there. Names can be any common data type (ints/strings/floats/etc.) Values can be a common data type, or uint8 blobs. It's really like a simple JSON object, but it's purely binary.
These packets are handled by a class named "gli_trace_packet" in the glicommon lib. This code handles the JSON and binary serialization/deserialization of trace packets. Both the tracer and replayer leverage this class to deal with trace files. The JSON trace files are a 1:1 direct rep of the binary data whenever possible. The JSON deserializer tries to be very forgiving in case the JSON text was manually edited.
There are also GL state snapshots, generated by glireplay's -trim command, which are currently always serialized as textual JSON as a seperate loose file. These snapshots describe the GL context state, and all live GL objects. It's not all the state that GL supports, but a decent chunk of it and everything that Source1 and Scaleform GL need. This is still a work in progress, I intend on serializing state snapshots directly to the binary trace using binary JSON. Right now the -trim stuff is still a work in progress.
