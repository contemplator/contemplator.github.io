## 初次下載使用

### clone 專案到本地

```
$ git clone https://github.com/contemplator/blog.git
```

### 使用 terminal 或其他命令提示列工具打開到專案位置

```
$ cd blog
```

### 執行 npm 套件下載

```
$ npm install
```

### 下載模板套件到專案內

```
$ git clone https://github.com/contemplator/hexo-theme-material-flow.git themes/material-flow
```

## 建立新的文章

```
$ npm run new --file=filename
```

## 運行 server，查看樣式

```
$ npm start
```

## 發佈到 Server 供大家瀏覽

```
$ npm run deploy
```

PS. 執行 npm run build 以及 npm run deploy 時要確保 node 版本在 12 以下，超過 12 的版本，index.html 內容都會為空

## 分類

- AWS
- Angular
- CSS
- Firebase
- Git
- Google
- Hexo
- Javascript
- Markdown
- MySql
- Nginx
- Nodejs
- Npm
- OSX
- Rxjs
- Ubuntu
- Visual Studio Code
- Web
- 使用者體驗
- 工作筆記
- 日記
- 羽球日記
- 讀書筆記
- Vue
- Vite

## Note

### reading 'data' 遇到 undefined 錯誤

```
FATAL Something's wrong. Maybe you can find the solution here: https://hexo.io/docs/troubleshooting.html
TypeError: Cannot read properties of undefined (reading 'data')
at module.exports
```

因為 hexo-pwa 套件在較新版本的 Hexo 中，讀取文章資料的方式與舊版不同導致的。我已經直接修正了 serviceWorker.js 中的程式碼，讓它可以正確讀取文章列表。

修改檔案：/node_modules/hexo-pwa/lib/serviceWorker.js
找到下面內容取代掉

```
module.exports = function (locals) {
  let config = this.config.pwa.serviceWorker;

  // get precache urls
  let precacheUrls = (config.preload && config.preload.urls) || [];

  let postsCount = config.preload.posts;
  let posts = locals.posts.sort('-date').toArray();

  let post;
  for (let i = 0; i < posts.length && postsCount > 0; i++, postsCount--) {
    post = posts[i];
    precacheUrls.push('/' + post.path);
  }

  let data = {
    buildTime: Date.now(),
    precacheUrls,
    opts: config.opts || {},
    routes: config.routes
  };

  return {
    path: config.path,
    data: compiledSWTpl(data)
  };
};

```