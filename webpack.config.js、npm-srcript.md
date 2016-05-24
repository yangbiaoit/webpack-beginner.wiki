[详解前端模块化工具-Webpack](https://segmentfault.com/a/1190000003970448)

[webpack 中文指南](http://zhaoda.net/webpack-handbook/install.html)

npm scripts 相关文档

[npm scripts](http://www.cnblogs.com/zldream1106/p/why-npm-scripts.html)

[npm scripts 兴趣部落](https://www.zybuluo.com/yangfch3/note/249328)

## webpack 学习笔记
   [咸鱼老弟的博客](http://www.cnblogs.com/xianyulaodi/p/5314769.html)
```javascript
   $ webpack -h
   $ webpack       //最基本的启动webpack方法，执行一次编译  for building once for development
   $ webpack -w 或  --watch //增量编译，监听变动并进行自动实时打包更新 for continuous incremental build in development (fast!)
   $ webpack -p // 压缩混淆脚本，对打包后的文件进行压缩，for building once for production (minification)
   $ webpack -d // 生成 SourceMaps映射文件，告知哪些模块被最终打包到哪里，方便调试。 to include source maps
   $ webpack --display-error-details 查看查找过程，方便出错时能查阅更详尽的信息
   $ webpack --config XXX.js 使用另一份配置文件来打包
   webpack --colors 输出结果带彩色，比如：会用红色显示耗时较长的步骤
   webpack --profile 输出性能数据，可以看到每一步的耗时
   webpack --display-modules 默认情况下node_modules下的模块会被隐藏，加上这个参数可以显示这些被隐藏的模块
```