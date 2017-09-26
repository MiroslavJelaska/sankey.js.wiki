## Prerequisite
Installed and up-to-date:
* git → [git-scm.com](https://git-scm.com/)
* node.js → [nodejs.org](https://nodejs.org/en/)
* npm → [npmjs.com](https://www.npmjs.com/)
* webpack → Webpack should be globally installed. For installation instructions visit [webpack.js.org > getting-started](https://webpack.js.org/guides/installation/).
* bower → bower should be globally installed. For installation instructions visit [bower.io](https://bower.io/).

## How to run project?
Project uses ES6, and Webpack with Babel. First you need to setup _sankey_ project and then _preview_ project since the second one uses files generated in the first one.

#### 1. Setup _sankey_ project (library itself)
1. Change directory to _sankey.js/sankey_.
2. Restore bower components.
```
bower
```
3. Restore npm packages.
```
npm install
```

_Tip:_ Instead of _npm_ you can also use [_yarn_](https://yarnpkg.com).
```
yarn install
```
3. Transpale JavaScript code using webpack.
```
webpack
```
4. You're done. If you plan to modify source code take a look at ```webpack --watch``` which will continuously bundle your code when file change happens. [Find out more.](https://webpack.js.org/configuration/watch/#watch)
#### 2. Setup _preview_ project
1. Change directory to _sankey.js/preview_
2. Restore npm packages.
```
npm install
```
3. Run webpack.

```
webpack
```
4. Run server from project root folder i.e. '_sankey.js_'. There are many options available but here I will use node [__http-server__](https://www.npmjs.com/package/http-server).
```
http-server
```
5. Visit localhost address _sankey.js/preview/index.html_. _http-server_ runs it by default on [http://127.0.0.1:8080](http://127.0.0.1:8080).

| 👉 Tip|
| ------ |
| To avoid manual recompile on every file change run ```webpack --watch```. It will make webpack watch for file changes and recompile source code when change happens. To find out more take a look at [webpack.github.io > watch-mode](https://webpack.github.io/docs/tutorials/getting-started/#watch-mode) |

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