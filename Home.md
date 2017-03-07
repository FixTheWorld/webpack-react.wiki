# 开发步骤
1.如果有package.json直接在cmd中cd到项目目录并使用cnpm install并跳过步骤2,如果没有，使用npm init 创建package.json并进入步骤2<br/>
2.使用cnpm install --save-dev 模块名 创建各模块，使用到的模块有<br/>
gulp<br/>
gulp-sass<br/>
gulp-minify-css<br/>
gulp-jshint<br/>
gulp-uglify<br/>
gulp-webpack<br/>
jsx-loader<br/>
3.项目根目录下创建gulpfile.js，内容如下<br/>
4.根目录下创建webpack.config.js，内容如下<br/>
5.创建assets/main.js<br/>
6.创建index.html<br/>
7.创建assets/css/style.scss<br/>
8.cmd中cd到项目目录运行命令 gulp<br/>
9.浏览器中输入index.html查看效果<br/>

# 其他
前提，电脑上装有nodejs和淘宝镜像cnpm<br/>
在当前目录下执行相关命令会生成node_modules文件夹<br/>
Readme.md和wiki不会玩，帖了代码搞得格式乱七八糟的，之后再看