Welcome to the media wiki!

### What is it?
`Media` and `MediaUI` are two parts of a browser based media playing framework. 

### Another browser media player you say? 
This player is specifically designed to overcome some issues we've been having in the [Adapt Community](https://github.com/adaptlearning) with [mediaelementjs](https://www.mediaelementjs.com/).

* Layout thrashing
* High resource utilisation
* Not designed for single page web application
* Difficult to modify and extend
* Badly integrates evergreen third party libraries
* Cannot detach from its source tag
* Too tightly coupled to itself
* Overly complicated accessibility
* Cannot cover the window with controls and captions visible
* etc etc

### Languages, frameworks and dialects
* ES5 JavaScript (ES6 is too heavy and allows too many extras for basic IE11 support)
* [LESS](http://lesscss.org) (For compiling, minify and producing source maps for stylesheets)
* JSON (ARIA labels for controls, thanks to [VideoJS](https://github.com/videojs/video.js/tree/master/lang))
* [ARIA](https://www.w3.org/WAI/standards-guidelines/aria/) (For accessibility)
* HTML (For layouts)
* WOFF (For iconography, thanks to [VideoJS fonts](https://github.com/videojs/font/blob/master/LICENSE))

### Indirect helper
* [jQuery](https://jquery.com/) (For some integrations and ideas)
* [Backbone](http://backbonejs.org/) (For inheritance and class ideas)

### Supported environments
* IE11
* Edge
* Chrome (Android, Windows, Linux, OSX)
* Firefox (Windows, Linux, OSX)
* Safari (iOS, OSX).

### Structure
#### `Util`
This section of the framework is responsible for smoothing JavaScript and DOM APIs across the browser environments.
It implements a small set of ajax, class, properties, animation frame and dom helpers. It is based strongly on Backbone and jQuery but without direct dependency (as the library needs to be self contained).

#### `Media`
This part of the framework adds, modifies or re-implements parts of the [HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) API. It has a 1:1 relationship with the Element it represents, routing and supplementing the behaviours of that element.

#### `MediaUI`
This is the front end behaviour, extending `Media` to provide the assignable foundations of a media player but with no layout or styling. It includes the language files referenced above.  
Note: All `MediaUI` behaviours must be architecturally separate from their DOM representations, the layout and style-sheet of the must be replaceable. As much as possible, each unit of behaviour must be represented independently and be independently assignable, distinct behaviours should not cross utilise each other but instead be structured hierarchically.

##### `Default Layout`
This section is bundled with `MediaUI`, it provides a template, style-sheet and font for a basic media player. 

### Intent
1. All parts of the framework must be accessible for modification at run-time
2. Each part of the framework must not depend on any tier above it
3. Run-time DOM changes to the HTMLMediaElement and its children or framework configurations must have an immediate effect
4. Behaviours must be easy to extend and read
5. The run-time interface must be enumerable-with-intent, allowing developers to see which parts of the API are intended to be used
6. Best efforts must be made to avoid layout thrashing and cpu utilisation
7. The framework should always inform the developer when it cannot perform a function or unable to find an API