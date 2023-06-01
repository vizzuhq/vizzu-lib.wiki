This wiki contains information for contributors. If you are looking for information about how to use Vizzu, please visit our [documentation site](https://lib.vizzuhq.com).

# Welcome Vizzu Contributor!

Our [Roadmap page](Roadmap) is a comprehensive list of tasks we want to do in the future.  
It is a good place to start if you want to contribute to Vizzu.
In case you have something else in mind, that's awesome and we are very interested in hearing about it.

If you would like to discuss something or you have any questions or ideas please contact us at our Slack #dev channel (see [Contact](https://github.com/vizzuhq/vizzu-lib#contact)).
# Issues

You can find our open issues in the project's [issue tracker](https://github.com/vizzuhq/vizzu-lib/issues).
Please let us know if you find any issues or have any feature requests there. 

# Developer guides

You can find information about how to work on the project in the following guides:

- ### [Building the project >](https://github.com/vizzuhq/vizzu-lib/blob/main/project/build.md)
- ### [Testing the project >](https://github.com/vizzuhq/vizzu-lib/blob/main/test/test.md)
- ### [Generating documentation >](https://github.com/vizzuhq/vizzu-lib/blob/main/docs/build.md)

Feel free to fork the project and send us a pull request. Any contribution you make is greatly appreciated.

# Opportunities for Contribution

## For Javascript developers

Despite Vizzu's core being written in C++, there are a lot of ways you can contribute:
* fix [issues](https://github.com/vizzuhq/vizzu-lib/issues) with JS API
* create [addons](Roadmap#planned-addons-js)
* create [howtos](Roadmap#planned-exampleshowtos)
* or just build on Vizzu and create an app or dataviz. We'd love to see what you build and assist you along the way if you need any help.

## For C++ developers
 
Check out our [roadmap](Roadmap#planned-core-features) for planned features.

## For others

We would be happy to see Vizzu become available in a growing number of different environments.
We'd very much appreciate your help in the following: 
* Bindings for different programming languages
* Integrations for different software
* Connectors to data sources, databases

See [planned bindings and integrations](Roadmap#planned-bindingsintegrations).

# Nightly builds 

Vizzu uses a CI build environment. The builds are available on the following URLs. 
However, you should use these only for development purposes since they are subject to
frequent and sometimes unstable changes.

* build from the HEAD commit of the main branch: 
  
  https://vizzu-lib-main.storage.googleapis.com/lib/vizzu.js
  
  and the minified, boundled version:
  
  https://vizzu-lib-main.storage.googleapis.com/lib/vizzu.min.js
  
* all builds on the main branch of the past 30 days:
  
  https://vizzu-lib-main-sha.storage.googleapis.com/lib-HASH/vizzu.js
  
  where HASH is the first 7 character of the commit's git hash.

