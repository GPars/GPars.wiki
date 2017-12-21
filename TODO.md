This page is a collection of things that need doing to GPars.

The primary focus is to get a GPars 2.0 release.

The base version of JDK for GPars 2.0 is JDK8.

Decide whether to move all the code to being Java or Groovy with judicious use of @StaticCompile.

Make all the current failing tests pass. The removal of the `ParallelArray` class has meant that some GPars API
implementation has been commented out, some deleted, and some is left with failing tests. Decisions needed
are: which API feature to remove permanently, and which to reimplement using `Streams`.

There needs to be a review of all the actor, dataflow, active objects, etc. code, i.e. everything in GPars
not associated with the `ParalleArray` to see what can be done given the change of base version of JDK from
7 to 8.

The build needs setting up so as to make a release to Maven Central via Bintray.

Thought needs to be put towards making GPars a module in the JDK9 sense. 

The extant issues need triaging to see if they can be fixed, turned into a fixable thing, or removed.

Have to decide if projects are worth using.

Add new issues as small things are discovered.

The documentation needs updating for all the changes.