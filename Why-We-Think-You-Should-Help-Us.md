Basically, we're in a titanic battle to tame GL over here and we need your help. vogl in its current form represents around one year of effort by a tiny team inside of Valve and we now believe we have enough of a beachhead established to grow the team without constantly stepping on each other's toes. 

We were asked a simple question shortly after vogl's open source release: "why should I help you?" If you want to see more games on Linux then game developers are going to need much better tools for graphics (and CPU!) debugging. The existing open source tools fill important niches, but in general these tools are not tuned or optimized for the needs of game developers.

We need developers and testers, so even if you can't code you can still make a big difference. If you're just learning OpenGL and want something fun to break while messing around between Dota2 or TF2 sessions then go ahead and do it (and then submit a bug report). Or, if you submit a graphics bug on one of our Linux games then be sure to upload a vogl trace somewhere and put the link in the bug report.

***

The other question we get a lot: "What does vogl do that apitrace can't?" Right now vogl does full-stream tracing/replaying, just like apitrace, but more importantly it can create (while intercepting or replaying) "deep" GL state snapshots which are fully serializable and restorable to brand new GL contexts. State snapshots are a critical feature, because debugging large (typically multi-gigabyte) full-stream traces is awkward at best. 

The concept may seem trivial but trust us, it's very hard to do in practice and there are a massive number of details to get right. The GL state vector is _massive_, and a surprising amount of critical state is not directly reachable via plain API calls (so shadowing during tracing and playback is required). To make things even more interesting, in order to retrieve all GL context state you must sometimes temporarily modify some other GL state. So unless you're very careful you can cause the traced app (or the replay) to diverge.

State snapshots can be losslessly serialized to JSON and played back directly in this form. We've been careful to make sure the JSON is human readable/editable as much as possible. You can grep the JSON, hand edit it, etc. You can also convert the JSON back to binary again like nothing happened.

During replaying a trace with a snapshot the entire state vector is restored in a way that allows us to continue playing back your app's GL calls as if nothing happened. We feel strongly that a GL debugger built on top of a _non_-restorable state snapshot system can't be fully trusted or tested. A state snapshot system can be used as the springboard, or foundation, of a full debugger. The UI component of vogl's debugger ultimately is just a viewer/editor of state snapshot objects. State snapshots also enable a number of other important features, such as keyframe generation and "on the fly" tracing (where you hit a key and the previous X secs are recorded to a trace), etc.

