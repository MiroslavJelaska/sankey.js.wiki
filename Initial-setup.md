## Prerequisite
Installed and up-to-date:
* git → [git-scm.com](https://git-scm.com/)
* node.js → [nodejs.org](https://nodejs.org/en/)
* npm → [npmjs.com](https://www.npmjs.com/)
* webpack → Webpack should be globally installed. For installation instructions visit [webpack.js.org > getting-started](https://webpack.js.org/guides/installation/).
* bower → bower should be globally installed. For installation instructions visit [bower.io](https://bower.io/).

## How to run preview project?
Project uses ES6, and Webpack with Babel.
1. Change directory to _sankey.js/preview_
2. __Restore npm packages.__
```
npm install
```

_Tip:_ Instead of _npm_ you can also use [_yarn_](https://yarnpkg.com).
```
yarn install
```
3. __Run webpack__

```
webpack
```
4. Run server from project root folder i.e. 'sankey.js'. There are many options available but here I will use node [__http-server__](https://www.npmjs.com/package/http-server).
```
http-server
```
5. Visit localhost address. _http-server_ runs it by default on [http://127.0.0.1:8080](http://127.0.0.1:8080).


## Load sankey.js and its dependancies.
Has following dependancies:
   * [🔗 d3.js](https://d3js.org/) - Used for loading SVG images, rendering SVG nodes&links. 
   * [🔗 lodash](https://lodash.com/)  - Utility library used to at some occasions to write more elegant.
   * [🔗 js-enumeration](https://github.com/MiroslavJelaska/js-enumeration) - Small library which makes handling enumerations easier.


| 👉 Note|
| ------ |
|Currently dependancies are not automatically imported using __bower__ or __npm__. Include them from your local file system or CDN.|

***
<p align="center">
<a href="../wiki/2.-How-to-use%3F">⬅️ How to use? (2.)</a> 
💈 
<a href="../wiki/Custom-entities-and-shapes">Custom entities and shapes (2.ii.) ➡️ </a>
</p>