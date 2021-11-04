# Vizzu Development 

This page contains information for contributors. If you are looking for information about how to use Vizzu, please visit our [documentation site](lib.vizzuhq.com).

Welcome Vizzu Contributor!

Here we tried to prepare a comprehensive list of tasks we plan to do in the future.  
If you are planning to contribute to Vizzu, check out if you find anything interesting for you,
or if you already have anything else in mind, we are really interested in hearing about it.

If you would like to discuss or have any questions about any of these tasks, or other features,
addons ideas you may have, contact us at our Slack #dev channel (see [Contact](README.md#contact)).

### For Javascript developers

Despite of Vizzu core is written in C++, there are a lot of ways you could contributor as a Javascript developer:
* fix [issues](https://github.com/vizzuhq/vizzu-lib/wiki/Home/_edit#issues) with JS API
* create [addons](https://github.com/vizzuhq/vizzu-lib/wiki/Home/_edit#planned-addons-js)
* create [howtos](https://github.com/vizzuhq/vizzu-lib/wiki/Home/_edit#planned-exampleshowtos)
* or just build on Vizzu and create an app or dataviz using it.

### For C++ developers

Check out or [roadmap](https://github.com/vizzuhq/vizzu-lib/wiki/Home/_edit#road-map-core) for planned core features.

### Other

We would be happy if Vizzu would be available in a growing number of different environments.
Where you can help in this dream is to create 
* Bindings for different programming languages
* Integrations for different software
* Connectors to data sources, databases

(see https://github.com/vizzuhq/vizzu-lib/wiki/Home/_edit#planned-bindingsintegrations)

## Issues

You can find our open issues in the project's [issue tracker](https://github.com/vizzuhq/vizzu-lib/issues).
Please let us know if you find any issues or have any feature requests there. 

## Road map (Core)
* Multi-chart support:
  * multiple charts on the same canvas
  * common dataset for multiple charts
  * Nested char support (complete chart inside chart marker, e.g. scatter-plot with piecharts as markers)
* Data:
  * Various data aggregation methods (min, max, mean, sum, sumif(filter), deviance, ...)
  * Time-series handling (auto-detection of time/date data series, aggregate by day/month/etc)
  * Database interface/data binding
* Animation: 
  * staggering
  * support animation between charts using different data series
* Legend 
  * layout positioning
  * item sorting
* Plot
  * Map support
  * Spline support on line/area charts
  * Multiline text support
  * Mouse zoom/scroll
  * Permanent marker selection
* Axis:
  * Multi-axis support
  * Logarithmic axis scale
  * Function as min/max range
  * configurable axis guide steps
* Rendering
  * OpenGL(WebGL) rendering
  * [Skia](https://skia.org/) library rendering
  * SVG rendering
* Accessibility support

## Planned Addons (JS)
* UI Widgets
  * (Video-like) player bar
  * Presentation control bar
  * Range selector bar
  * Style editor widgets (for axis, plot, marker, ...)
* APIs/API extensions
  * WebComponent
  * Presets (for common chart types e.g. bar, pie, ...)
  * Suggestion API (auto chart type selection based on use case: comparison, composition, relationship, distribution)
  * Analist API (drilldown, aggregate, split, stack)
  * Templates
    * racing bar chart
    * scrollytelling template
* Data
  * CSV input
  * JSON-stat input
  * Apache Arrow input
* Export
  * Video export
  * Gif export
  * SVG export
* Style
  * Themes (dark,light,contrast,...)

## Planned bindings/integrations

* Python binding
* Jupyter notebook integration
* C++ Skia widget

## Planned Examples/Howtos
* Scaleable/responsive chart
* Filtering values with combobox
* Filtering datetime values with slider
* Putting captions on the chart

# Developer guides

You can find information about how to work on the project in the following guides:

* [Building the project](project/build.md)
* [Testing the project](test/test.md)
* [Generating documentation](docs/build.md)

Feel free to fork the project and send us a pull request. Any contribution you make is greatly appreciated.

If you have any questions regarding Vizzu development, contact us at our Slack #dev channel (see [Contact](https://github.com/vizzuhq/vizzu-lib#contact)).

# Nightly builds 

Vizzu uses a CI build environment. The builds are available on the following URLs. 
However you should use these only for development purposes since they are subject to
frequent and sometimes unstable changes.

* build from the HEAD commit of the main branch: 
  
  https://vizzu-lib-main.storage.googleapis.com/lib/vizzu.js
  
  and the minified, boundled version:
  
  https://vizzu-lib-main.storage.googleapis.com/lib/vizzu.min.js
  
* all builds on the main branch of the past 30 days:
  
  https://vizzu-lib-main-sha.storage.googleapis.com/lib-HASH/vizzu.js
  
  where HASH is the first 7 character of the commit's git hash.

