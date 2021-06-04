## /src/page/document.ejs
UmiJS是基于React，React组件必须挂载到html的dom元素中。所以document.js提供了挂载点。

如何在doument.ejs中引入配置变量。
```html
<script src="<%= context.config.publicPath %>/lib/my.js"></script>
```