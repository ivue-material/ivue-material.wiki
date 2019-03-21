### 项目启动


``` bash
# 安装工程依赖
npm install

# 在本地启动调试 dev
npm run dev

# 构建线上生产环境产物
npm run dist

# 在本地运行测试用例
npm run test

```

---

### 目录结构

```
├── build                  webpack 相关配置
├── dist                   打包后生产物
├── examples               组件测试页面，用于测试组件
├── node_modules
├── src                    代码编写的目录（该目录为使用WePY后的开发目录）
|   ├── components         ui 组件存放地址
|   |   ├── ivue-affix
|   |   |   ├── index.js
|   |   |   └── ivue-affix.vue
|   |   └── ivue-auto-complete
|   |       ├── index.js
|   |       └── ivue-auto-complete.vue
|   |
|   |
|   ├── locale              国际化语言配置
|   |
|   |
|   ├── styles              ui 组件样式
|   |   ├── animation       transition 动画样式（运动速度，贝塞尔曲线，运动时间等）
|   |   |
|   |   └── components      存放组件样式（sass）
|   |   |
|   |   └── theme           ui 主题样式（颜色库）
|   |   |
|   |   └── custom.scss     样式公共变量
|   |   |
|   |   └── mixins.scss     样式公共方法（公共动画方法，input placeholder样式修改等）
|   |
|   |
|   ├── utils               ui 组件常用方法
|   |   ├── directives      vue 指令方法
|   |   |
|   |   └── icons           封装的 svg 图标
|   |   |
|   |   └── mixins          vue mixins 方法
|   |
|   ├── pages
|   |   ├── index.wpy
|   |   └── other.wpy
|   └── app.wpy
|—— static                 静态文件存放
|—— test                   用于测试用例
└── package.json           项目的package配置

```
---

### 代码规范

 - 每个组件中的逻辑必须详细写出注释，
    ```
   如：
   /*
     * XXXXXX
     *
     * @type {Number, String}
   */
    ```
- 如组件中需要用到的方法在公共方法中存在请使用公共方法
- 如需用到指令相关插件请把指令源码抽离出来写入 directives 文件夹
- 每个组件的样式都必须抽取出来，如有重复样式(12px,12px)请抽离出来变成一个变量 $size: 12px;

---
