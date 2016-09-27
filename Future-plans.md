These are some of the things we want to work on in Arva when we get the chance:

* Controllers should be loaded and injected automatically, without having to import+inject them yourself every time you create a new one.
* When the [Javascript SIMD API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SIMD) becomes available, we can speed up the transformation matrix calculations and boost performance. 
* The data layer of Arva could be done in a Web Worker to take some load off the main UI thread.