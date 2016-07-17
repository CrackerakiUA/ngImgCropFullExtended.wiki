[Wiki](Demos)> [Screenshots]> [Browser/device support]> [Options]> **Installing**

## Installing

#### Download directly
- [Download ngImgCropExtended](https://github.com/CrackerakiUA/ngImgCropExtended/archive/master.zip) files from GitHub.

#### Bower
	bower install ngImgCropFullExtended

#### NPM
	npm install ng-img-crop-full-extended

#### Meteor
	meteor add correpw:ng-img-crop-full-extended

#### JSPM
	import "ng-img-crop-full-extended/compile/unminified/ng-img-crop.js";

### Add files

Add the scripts to your application. Make sure the `ng-img-crop.js` file is inserted **after** the `angular.js` library:

```html
<script src="angular.js"></script>
<script src="ng-img-crop.js"></script>
<link rel="stylesheet" type="text/css" href="ng-img-crop.css">
```

### Add a dependency

Add the image crop module as a dependancy to your application module:

```js
var myAppModule = angular.module('MyApp', ['ngImgCrop']);
```
