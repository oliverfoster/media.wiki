### What is it?
`Media` and `MediaUI` are two parts of a browser-based media-playing framework. 

### Another browser media player you say? 
This player is specifically designed to overcome some issues we've been having in the [Adapt Community](https://github.com/adaptlearning) with [mediaelementjs](https://www.mediaelementjs.com/).

* Layout thrashing / high resource utilisation
* Not designed for single page web application
* Difficult to modify and extend / too tightly coupled
* Evergreen third party libraries integration keeps breaking (understandably)
* Accessibility is too heavy

The more video we do, the more problematic it becomes using a third-party library. We do love mediaelementjs, but it seems time to move on.

### Languages, frameworks and dialects
* ES5 JavaScript (ES6 is too heavy and allows too many extras for basic IE11 support)
* [LESS](http://lesscss.org) (For compiling, minifying and producing source maps for style-sheets)
* JSON (ARIA labels for controls, thanks to [VideoJS](https://github.com/videojs/video.js/tree/master/lang))
* [ARIA](https://www.w3.org/WAI/standards-guidelines/aria/) (For accessibility)
* HTML (For layouts)
* WOFF (For iconography, thanks to [VideoJS fonts](https://github.com/videojs/font/blob/master/LICENSE))
* [Closure Compiler](https://www.npmjs.com/package/google-closure-compiler) (For compiling, minifying and producting source-maps for the JavaScript)
* [Java](https://www.java.com/en/download/) (Closure Compiler is written in Java and need a run-time environment)

### Indirect helpers
* [jQuery](https://jquery.com/) (For some integrations and ideas)
* [Backbone](http://backbonejs.org/) (For inheritance and class ideas)

### Supported environments
* IE11
* Edge
* Chrome (Android, Windows, Linux, OSX)
* Firefox (Windows, Linux, OSX)
* Safari (iOS, OSX).

### Structure
#### [`Util`](https://github.com/cgkineo/media/wiki/Util)
This section of the framework is responsible for smoothing JavaScript and DOM APIs across the browser environments.
It implements a small set of ajax, class, property, animation frame and DOM helpers. It is based strongly on Backbone and jQuery but without direct dependency, as the library needs to be self contained.

#### [`Media`](https://github.com/cgkineo/media/wiki/Media)
This part of the framework adds, modifies or re-implements parts of the [HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) API. It has a 1:1 relationship with the Element it represents, routing and supplementing the behaviours of that element. It contains some of the core functionality required to make a cross-platform player without having to pick a View framework (Backbone, VueJS, React etc).

#### [`MediaUI`](https://github.com/cgkineo/media/wiki/MediaUI)
This is the front end behaviour, extending `Media` to provide the assignable foundations of a media player but without layout or styling. It includes the language files referenced above.  
Note: All `MediaUI` behaviours must be architecturally separate from their DOM representations, the layout and style-sheet of the user interface must be replaceable. As much as possible, each unit of behaviour must be represented independently and be independently assignable, distinct behaviours should not cross utilise each other but instead be structured hierarchically.

##### [`Default Layout`](https://github.com/cgkineo/media/wiki/MediaUI_DefaultLayout)
This section is bundled with `MediaUI`, it provides a template, style-sheet and font for a basic media player. 

### Intent
1. All parts of the framework must be accessible for modification at run-time
2. Each part of the framework must not depend on any tier above it
3. Run-time changes to the HTMLMediaElement and its children or to the framework configurations must have an immediate effect
4. Behaviours must be easy to extend and read
5. The run-time interface must be enumerable-with-intent, allowing developers to see which parts of the API are intended to be used
6. Sourcemaps must be present
7. Best efforts must be made to avoid layout thrashing and cpu utilisation
8. The framework should always inform the developer when it cannot perform a function or is unable to find an API