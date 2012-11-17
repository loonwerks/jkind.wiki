There are many differences between JKind and pkind. Here we highlight only the major differences which might cause problems when switching between the two.

Behavioral Differences
----------------------
* The JKind base process always starts at k=1, and thus always returns minimal length counter-examples
* The JKind inductive process starts at k=0, and thus catches properties which are direct consequences of the transition relation
* In JKind, invariant generation is enabled by default
* JKind ignores the --%MAIN annotation and always treats the last node in a file as the main one
* JKind has full support for multiple nodes in a Lustre file
* JKind slices counterexamples based on each property's cone of influence, thus properties are not grouped together in the XML file
* JKind supports assertions in the main node (assertions in subnodes are ignored, though in the future they may be treated as proposed invariants)

JKind Limitations
-----------------
* JKind invariant generation is more limited than in pkind
* JKind does not produce inductive counter-examples, but this should be easy to add when requested
* JKind only supports Yices as a back-end solver. Other solvers will be added by request
* JKind does not support abstraction or path compression
* JKind does not perform any inlining
* JKind does not perform termination checking