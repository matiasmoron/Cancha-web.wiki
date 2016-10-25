var gulp     = require('gulp');
var gutil    = require('gulp-util');
var cache    = require('gulp-cached');

var sass     = require('gulp-sass');
var cleanCss = require('gulp-clean-css');
var srcmaps  = require('gulp-sourcemaps');

var jshint   = require('gulp-jshint');

var cssPath = [
	'css/rrhh/empleo/**/*.scss',
	'css/rrhh/epprueba/**/*.scss',
	'css/rrhh/sml/**/*.scss',
	'css/seh/relevamiento_riesgos/**/*.scss',
	'css/seh/configuracion/**/*.scss',
	'!css/font-awesome/**'
];

gulp.task('default',['watches'],function(){
	return;
});

gulp.task('jshint',function(){
	return gulp.src('js/sucursales/la_dulce/*.js')
			.pipe(jshint())
			.pipe(jshint.reporter('jshint-stylish'))
			.pipe(jshint.reporter('fail'))
});

gulp.task('css',function(){
	return  gulp.src(cssPath,{base:'./'})
			.pipe(srcmaps.init())
			.pipe(sass().on('error',sass.logError))
			.pipe(cleanCss())
			.pipe(srcmaps.write())
			.pipe(gulp.dest('./'));
});

gulp.task('watches',function(){
	gulp.watch(cssPath,['css']);
});