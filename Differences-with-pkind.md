Behavioral Differences
----------------------
* In JKind, the base process always starts at k=1, and thus always return minimal length counter-examples
* In JKind, invariant generation is enabled by default

JKind Limitations
-----------------
* JKind does not support abstraction or path compression
* JKind does not perform any inlining
* JKind does not perform termination checking
* JKind does not produce inductive counter-examples, but this should be easy to add when requested
* JKind only supports Yices as a back-end solver. Other solvers will be added by request

Future Differences
------------------
The following features are planned for JKind and will cause its behavior to differ from pkind.

* Support for assertions (in the main node)
* Individual slicing for counter-examples. This means properties will no longer be grouped together in the XML file.