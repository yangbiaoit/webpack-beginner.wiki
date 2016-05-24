[详解前端模块化工具-Webpack](https://segmentfault.com/a/1190000003970448)

[webpack 中文指南](http://zhaoda.net/webpack-handbook/install.html)

npm scripts 相关文档

[npm scripts](http://www.cnblogs.com/zldream1106/p/why-npm-scripts.html)

[npm scripts 兴趣部落](https://www.zybuluo.com/yangfch3/note/249328)

## webpack 学习笔记
   [咸鱼老弟的博客](http://www.cnblogs.com/xianyulaodi/p/5314769.html)
```javascript
   $ webpack -h
   //最基本的启动webpack方法，执行一次编译  for building once for development
   $ webpack
   //增量编译监听变动并进行自动实时打包更新for continuous incremental build in development (fast!)       
   $ webpack -w 或  --watch 
   // 压缩混淆脚本，对打包后的文件进行压缩，for building once for production (minification)
   $ webpack -p
   // 生成 SourceMaps映射文件，告知哪些模块被最终打包到哪里，方便调试。 to include source maps 
   $ webpack -d 
   //查看查找过程，方便出错时能查阅更详尽的信息
   $ webpack --display-error-details 
   // 使用另一份配置文件来打包
   $ webpack --config XXX.js
   //输出结果带彩色，比如：会用红色显示耗时较长的步骤
   webpack --colors 
   //输出性能数据，可以看到每一步的耗时
   webpack --profile 
   //默认情况下node_modules下的模块会被隐藏，加上这个参数可以显示这些被隐藏的模块
   webpack --display-modules 
```

## webpack.config.js
``` javascript
var path = require('path');
var webpack = require('webpack');
/*
extract-text-webpack-plugin插件，
将你的样式提取到单独的css文件里，如果没有它的话，webpack会将css打包到js当中
 */
var ExtractTextPlugin = require('extract-text-webpack-plugin');
/*
html-webpack-plugin插件，webpack中生成HTML的插件，
可以将打包好的文件动态加载到html中
 */
var HtmlWebpackPlugin = require('html-webpack-plugin');
  
module.exports = {
    //配置入口文件，有几个写几个。我这里有两个文件。一个是所有我需要引入的文件，一个是我的入口文件，app.js
    entry: {
       //支持数组形式，将加载数组中的所有模块，但以最后一个模块作为输出,
       //比如下面数组里面的js,全部压缩在了vendor这个文件这里
　　　　vendor: ['react','react-dom','react-router'],
　　　 　app: [ './app.js'],
    },
    output: {
        //输出目录的配置，模板、样式、脚本、图片等资源的路径配置都相对于它.名字可以随便起
        path: path.join(__dirname, 'dist'),
        //很多教程的publicPath是这个，你会发觉不能动态加载到html中，会报错，实际上是下面的写法才对  
        // publicPath: '/dist/',
        //模板、样式、脚本、图片等资源对应的server上的路径               
        publicPath: '../',
        //每个页面对应的主js的生成配置。比如我的app.js打包后就为  js/app.bundle.js                
        filename: 'js/[name].bundle.js',
        //dundle生成的配置       
        chunkFilename: 'js/[id].bundle.js'   
    },
    module: {
        //加载器，关于各个加载器的参数配置。
        loaders: [ 
　　　　　　　　{
　　　　　　　　test: /\.js$/,
　　　　　　　　loaders: ['react-hot', 'babel'],
              //我需要打包的js所在的目录
　　　　　　　　include: [path.join(__dirname, ''), path.join(__dirname, 'router')]  
　　　　　　　},{
                test: /\.css$/,
                //配置css的抽取器、加载器。'-loader'可以省去
                loader: ExtractTextPlugin.extract('style-loader', 'css-loader')
            }, {
                test: /\.less$/,
                //配置less的抽取器、加载器。中间!有必要解释一下，
                //根据从右到左的顺序依次调用less、css加载器，前一个的输出是后一个的输入
                //你也可以开发自己的loader哟。有关loader的写法可自行谷歌之。
                loader: ExtractTextPlugin.extract('css!less')
            }, {
                //html模板加载器，可以处理引用的静态资源，默认配置参数attrs=img:src，
                //处理图片的src引用的资源
                //比如你配置，attrs=img:src img:data-src就可以一并处理data-src
                //引用的资源了，就像下面这样
                test: /\.html$/,
                loader: "html?attrs=img:src img:data-src"
            }, {
                //文件加载器，处理文件静态资源
                test: /\.(woff|woff2|ttf|eot|svg)(\?v=[0-9]\.[0-9]\.[0-9])?$/,
                loader: 'file-loader?name=./fonts/[name].[ext]'
            }, {
                //图片加载器雷同file-loader更适合图片可以将较小的图片转成base64，减少http请求
                //如下配置，将小于8192byte的图片转成base64码
                // base的好处可以看看这篇文章
                // [页面图片优化](http://www.zhangxinxu.com/wordpress/2012/04/base64-url-image-%E5%9B%BE%E7%89%87-%E9%A1%B5%E9%9D%A2%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96/)
                //
                test: /\.(png|jpg|gif)$/,
                loader: 'url-loader?limit=8192&name=./img/[hash].[ext]'
            }
        ]
    },
    plugins: [
        //加载jq
        new webpack.ProvidePlugin({ 
            $: 'jquery',
           //加载underscore
　　　　　　_:'underscore' 
        }),
        new webpack.optimize.CommonsChunkPlugin({
            // 将公共模块提取，生成名为`vendors`bundle
            name: 'vendors',
            //提取哪些模块共有的部分,名字为上面的vendor
            chunks: ['vendor'], 
            // 提取至少*个模块共有的部分
            minChunks: Infinity 
        }),
        //单独使用link标签加载css并设置路径，相对于output配置中的 publickPath
        new ExtractTextPlugin('css/[name].css'), 
             
        // 有几个页面就写几个
       new HtmlWebpackPlugin({  //根据模板插入css/js等生成最终HTML
             //favicon存放路径
             favicon:'./images/favicon.ico', 
             //生成的html存放路径，相对于 path
             filename:'/view/index.html',    
             //html模板路径
             template:'./index.html',   
             //允许插件修改哪些内容，包括head与body
             inject:true, 
             //为静态资源生成hash值  
             hash:true,
             //需要引入的chunk，不配置就会引入所有页面的资源.名字来源于你的入口文件    
             chunks: ['vendor', 'app'],
             //压缩HTML文件
             minify:{ 
                 //移除HTML中的注释   
                 removeComments:true,
                 //删除空白符与换行符   
                 collapseWhitespace:false    
             }
         })
         
        //热加载
        new webpack.HotModuleReplacementPlugin() 
    ],
    //使用webpack-dev-server，提高开发效率
    devServer: {
        contentBase: './',
        host: 'localhost',
        port: 3200, //比如我是监听3200端口
        inline: true, //可以监控js变化
        hot: true, //热启动
    }
}
```
