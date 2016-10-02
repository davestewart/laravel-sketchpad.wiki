# Live Reload

To have controllers, methods, and code reload **live** in the browser, set up your Gulp file using `gulp-watch` to watch any folders that contain PHP files you want to monitor for changes:

```javascript
// installation
npm init
npm install gulp --save-dev
npm install gulp-livereload --save-dev
touch gulpfile.js

// gulpfile
var gulp = require('gulp');
var livereload	= require('gulp-livereload');
gulp.task('default', function(){
    livereload({start: true});
    gulp.watch(['sketchpad/**/*', 'app/**/*']).on('change', livereload.changed);
}
```

