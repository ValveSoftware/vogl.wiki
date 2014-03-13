We were asked a simple question shortly after vogl's open source release: "why should I help you on vogl?" Basically, if you want to see more games on Linux then game developers are going to need much better tools for graphics (and CPU!) debugging. The existing open source tools fill important niches, but in general these tools are not tuned or optimized for the needs of game developers.

***

The other question we get a lot: "What does vogl do that apitrace can't?" Right now vogl does full-stream tracing/replaying, just like apitrace, but more importantly it can do "deep" GL state snapshots which are fully serializable and restorable to brand new GL contexts. State snapshots are a critical feature, because trying to debug huge X minute full-stream traces leads to incredibly slow debugging workflows.

The entire state vector is restored in a way that allows us to continue playing back your app's GL calls as if nothing happened. We feel strongly that a debugger built on top of a _non_-restorable state snapshot system can't be fully trusted or tested. Both vogl's tracer and replayer are able to make state snapshots, and the same C++ classes are used in both scenarios.

