# # # # # 开发步骤
1.如果有package.json直接在cmd中cd到项目目录并使用cnpm install并跳过步骤2,如果没有，使用npm init 创建package.json并进入步骤2
2.使用cnpm install --save-dev 模块名 创建各模块，使用到的模块有
gulp
gulp-sass
gulp-minify-css
gulp-jshint
gulp-uglify
gulp-webpack
jsx-loader
3.项目根目录下创建gulpfile.js，内容如下
var gulp=require('gulp');
var sass=require('gulp-sass');
var minifyCss=require('gulp-minify-css');
var jshint=require('gulp-jshint');
var uglify=require('gulp-uglify');
var webpack=require('gulp-webpack');
var webpackConfig=require('./webpack.config.js');

//sass编译为css并压缩
gulp.task('css',function(){
	gulp.src('assets/css/*.scss').pipe(sass()).pipe(minifyCss()).pipe(gulp.dest('build/css'));
});

//js使用jshint测试格式，使用webpack加载，uglify压缩
gulp.task('js',function(){
	gulp.src('assets/main.js').pipe(jshint()).pipe(webpack(webpackConfig)).pipe(uglify()).pipe(gulp.dest('build/'));
});

//监测文件变化则运行相关任务
gulp.task('watch',function(){
	gulp.watch('assets/css/*.scss',['css']);
	gulp.watch('assets/main.js',['js']);
});

gulp.task('default',['css','js','watch']);

4.根目录下创建webpack.config.js，内容如下
module.exports={
	entry:'./assets/main.js',
	output:{
		path:'/build/',
		filename:"[name].bundle.js"
	},
	module:{
		loaders:[{test:/\.js$/,loader:'jsx-loader'}]
	},
	plugins:[]
}

5.创建assets/main.js
var React=require('react');
var ReactDOM=require('react-dom');
ReactDOM.render(
	<div>helloWorld</div>,
	document.getElementById('output')
);

6.创建index.html
<!doctype html>
<html>
<head>
<meta charset='utf-8'/>
<title>webpack+react DEMO</title>
<link rel='stylesheet' href='build/css/style.css'>
</head>
<body>
	<div id='output' class='cj-main'>
		this is default text
	</div>
	<script src='build/main.bundle.js'></script>
</body>
</html>

7.创建assets/css/style.scss
$color:lightblue;
.cj-main{
	background-color:$color;
	padding:10px;
	border:solid 1px #ddd;
	border-radius:3px;
}

8.cmd中cd到项目目录运行命令 gulp
9.浏览器中输入index.html查看效果

# # # # # 其他
前提，电脑上装有nodejs和淘宝镜像cnpm
在当前目录下执行相关命令会生成node_modules文件夹