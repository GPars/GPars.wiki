This page is a collection of things that need doing to GPars.

The primary focus is to get a GPars 2.0 release.

The base version of JDK for GPars 2.0 is JDK8.

Add template parameters for all the use of Raw types, especially in the Java code, but also the Groovy code for use with @CompileStatic.

Check to see if there are any tests that are commented out that should not be especially if they then fail.

Make all the current failing tests pass. The removal of the `ParallelArray` class has meant that some GPars API
implementation has been commented out, some deleted, and some is left with failing tests. Decisions needed
are: which API feature to remove permanently, and which to reimplement using `Streams`.

There needs to be a review of all the actor, dataflow, active objects, etc. code, i.e. everything in GPars
not associated with the `ParalleArray` to see what can be done given the change of base version of JDK from
7 to 8.

Need to review all the utils and remove as much as possible.

All code needs checking to see if it old code and there are new idioms to replace them.

The build needs setting up so as to make a release to Maven Central via Bintray.

Thought needs to be put towards making GPars a module in the JDK9 sense. 

The extant issues need triaging to see if they can be fixed, turned into a fixable thing, or removed.

Have to decide if projects are worth using.

Add new issues as small things are discovered.

Sort out the GParsPool, GParsExecutorsPool, ForkJoinPool, and ParallelEnhancer given the removal of the underlying ParallelArray.  

The documentation needs updating for all the changes.

withPool() appears to introduce a parallel property but this fails. cf. src/test/groovy/groovyx/gpars/MapReduceSpockTest.groovy in the repository.