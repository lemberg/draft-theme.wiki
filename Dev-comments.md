Dev comments here
-----------------

### Gulpfile

#### SCSS
- scss lint used `.scss-lint.yml` config file and there are 3 statuses for rules - 0, 1, 2
  - 0 - will be ignored for lint
  - 1 - will be shown as warning and will pass the travis ci testing
  - 2 will throw an error
- also there is a watcher for icomoon font service - if you will change `icomoon/selection.json` file then file `_icons.scss` will be updated. By default `_icons.scss` file is placed in `scss/base`.


#### JS
- doc for JS Hints - http://jshint.com/docs/options/
- for JS compiling is used Webpack
  - all files from directory `js/bundle` will be compiled to file `js/dist/bundle.js`
  - all files from directory `js/standalone` will be compiled to separate files with same name into the `js/dist` directory