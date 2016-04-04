除了项目相关的参数，90% 的情况下是不需要用户自己配置这些参数的。下面列举的这些都是系统默认值

```javascript
const defaults = {
    /**
     * wo 中有两种路径
     * 1. 线上文件夹路径
     *    build/name/version/RELATIVE_DIR
     * 2. 样式文件图片引用路径
     *    production/name/version/RELATIVE_DIR
     */
    name: 'project_name',
    version: '0.0.0',

    production: 'http://your.domain.com/cdn-path/',

    /* 压缩文件头注释, 感叹号(!)打头的注释不会被压缩 */
    /* ----- example ----- */
    /*!Name: base.js
     * Date: 2015-51-20 17:21:6 */
    banner: '/*!Name: {{ name }}\n * Date: {{ date }} */\n',

    scripts: ['app/components/**/*.js'],
    styles: ['app/components/**/*.scss'],
    images: ['app/components/**/i/*.+(|png|gif)'],
    templates: ['app/views/*.html'],
    sprites: {
        cssName: '__sprite.scss',
        imgName: 'i/__sprite.png',
        items: []
    },

    source: 'app',
    view: 'views',
    component: {
        dir: 'components',
        config: 'config.js',
        test: '.test.html'
    },
    templateRefs:  ['app/components/*/*.html', 'app/views/*/*.html'],

    tests: ['app/tests/**'],
    assets: ['app/components/**/*.+(|css|cur)'],
    globalIgnore: ['!app/components/*/config.js'],
    watchIgnore: /\/maco\/|\/layout\/|config\.js|node_modules/,

    uglify: {
        mangle: {
            except: ['define', 'require', 'module', 'exports']
        }
    },
    cleanCSS: {},
    pngquant: {
        quality: '80-90',
        speed: 4
    },

    dest: 'build',

    server: {
        dir: '.www',
        port: 80,
        index: false
    },

    deploy: {
        host: '127.0.0.1',
        user: 'ftpuser',
        password: 'ftppass',
        parallel: 5,
        src: 'build/**',
        dest: './'
    },
    // Experimental
    release: {
        cmds: [
            'git pull origin master',
            'git tag {tag}'
        ],
        dest: 'build'
    }
};
```