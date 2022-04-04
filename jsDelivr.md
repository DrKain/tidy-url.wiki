As of 1.2.0 onward a webpacked version will be included in the `lib` directory. You can access this through [jsdelivr.net](jsdelivr.net).  

### Usage

For the latest version (from GitHub):  
**Warning:** Using this may break apps when the package updates.

```
https://cdn.jsdelivr.net/gh/DrKain/tidy-url/lib/tidyurl.min.js
```

Or a specific version from NPM (recommended):  
  
```
https://cdn.jsdelivr.net/npm/tidy-url@1.2.0/lib/tidyurl.min.js
```

### Example

You'd use this like so:

```html
<script src='https://cdn.jsdelivr.net/npm/tidy-url@1.2.0/lib/tidyurl.min.js'>
```
```js
tidyurl.clean('https://google.com');
```

### Userscript

You can also add this to any userscript with the following line:  

```js
// @require      https://cdn.jsdelivr.net/gh/DrKain/tidy-url/lib/tidyurl.min.js
```