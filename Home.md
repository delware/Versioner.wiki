This is work in progress. I want to describe the configuration problems we are having with the open source projects with Pharo, and what solutions we should follow. This wiki should be open for discussion. When most of the discussion is done, this should be moved to a more general place.

## Different strategies
There a different strategies in versioning. I do not want to advocate that certain strategies are wrong. Usually most strategies make sense, for a certain context. I do want to advocate that certain strategies are incompatible. And because of that, we need to have a common strategie to follow for open source projects. The focus of this discussion is the smalltalk open source projects, like Seaside, Magritte and Roassal.

## Examples
To make the problems that can occur concrete, I would like to introduce a few examples. These examples consist of concrete scenario's. I do not want to put people on these scenario's as I would like to illustrate the principles behind it.

### Seaside developer A
The first user I would like to introduce is a Seaside developer. This developer uses Seaside in production for his business. His main product is based on Seaside, so stability and reliability are much more important to him than new features. If he releases a version with a bug, this has impact on hundreds of users.

He develops in Pharo and deploys on Gemstone. Since his business depends on Seaside, he needs bugs in Seaside fixed and sometimes also new features. Most bugs he fixes himself and also most features he develops himself, often together with someone in the community.

### Magritte developer B


## Different Strategies
### Seaside developer A
The strategy of our Seaside developer is to maintain the latest version, and allow others to back port bug fixes in old versions when needed. Because of this he follows the following strategy:
- He regularly set's a fixed label (i.e. 3.3.1) that mark a version.
- For bug fixes the last index is increased.
- For features the second index is increased.
- For major changes, that include interface changes the first index is increased.
- He also sets "symbolic" labels like 3.3.x. This symbolic label is moved when bug fixes are made, but is not moved when features are added. So 3.3.x points to the latest 3.3. version.

This mixed strategy is quite flexible. 

### Reproducibility vs latest version
First I would like to address the importance to be able to reproduce a certain problem. 

When releasing your software, you deploy this software often somewhere else. Typically clients are allowed to file bug reports, one needs to be able to reproduce these kind of errors. In this case it is important that you are able to reproduce these errors. This is only possible, if one can exactly load the version that is deployed. In order to do so, one needs to version all projects that are included in the build.

When developing software, one usually wants to work with the latest version. When bug fixes are made, you do not want to fix them again, and when new bugs have been introduced, you want to encounter them, so you can fix them. Open source projects should be able to allow for both strategies. You want to support both:
- production systems that use the open source projects, and that need reproducibility
- development on your open source project, to allow for improvements

### TODO