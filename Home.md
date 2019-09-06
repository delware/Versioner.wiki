#Welcome to the Versioner wiki!
This is work in progress. I want to describe the configuration problems we are having with the open source projects with Pharo, and what solutions we should follow. This wiki should be open for discussion. When most of the discussion is done, this should be moved to a more general place.

## Different strategies
There a different strategies in versioning. I do not want to advocate that certain strategies are wrong. Usually most strategies make sense, for a certain context. I do want to advocate that certain strategies are incompatible. And because of that, we need to have a common strategie to follow for open source projects within Pharo.

### Stability vs latest version
The most common choice one has to make, is how important it is, to be able to reproduce a certain problem. 

When releasing your software, you deploy this software often somewhere else. Typically clients are allowed to file bug reports, one needs to be able to reproduce these kind of errors. In this case it is important that you are able to reproduce these errors. This is only possible, if one can exactly load the version that is deployed. In order to do so, one needs to version all projects that are included in the build.

When developing software, one usually wants to work with the latest version. When bug fixes are made, you do not want to fix them again, and when new bugs have been introduced, you want to encounter them, so you can fix them.

### TODO