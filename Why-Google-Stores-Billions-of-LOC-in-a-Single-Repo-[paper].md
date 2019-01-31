
As of 2016 google has a 2 billion LOC codebase. Manages everything in one shared repository with their own tool called Piper. 

The call their model *Trunk based development*: developers collaborate on code in a single branch called ‘trunk’ . When new features are developed, they still get pushed to trunk, but are hidden behind a feature flag
  * avoids the need for a development branch. Advantages of trunk-based dev: 
  * turning features on and off via configuration
  * eventually flags are retired
  * allows easy going back to previous version if problems

Advantages of single big repository: 
1. Simplifies Upstream--Downstream Awareness

> Developers must be able to explore the codebase, find relevant libraries, and see how to use them and who wrote them. Library authors often need to see how their APIs are being used. 

2. Enables tooling (E.g. Clipper) for removing unneeded dependencies (because they can do better dead code detection):

> Several efforts at Google have sought to rein in unnecessary dependencies. Tooling exists to help identify and remove unused dependencies, or dependencies linked into the product binary for historical or accidental reasons, that are not needed. Tooling also exists to identify underutilized dependencies, or dependencies on large libraries that are mostly unneeded, as candidates for refactoring.



More to read: 
- [Advantages and Disadvantages of a Monolithic Code Base](https://ai.google/research/pubs/pub47040) -- SEIP 2018-
- [Searching for Build Debt: Experiences Managing Technical Debt at Google](https://ai.google/research/pubs/pub37755)
- https://trunkbaseddevelopment.com/