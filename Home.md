# 安装本扩展
- 在扩展商店中搜索扩展 `LiteLoaderSE-Aids`
- 在 vsc 中使用快捷键 `Ctrl+P` 然后输入 `ext install moxicat.LLScriptHelper`

# 补全库辅助
LiteLoaderSE-Aids可以帮助你快速拉取社区补全库并实现自动配置、引入

## 配置补全库
初次安装本扩展会自动打开一个配置页面
或使用命```extension.llseaids.config``` 打开

此处允许你使用两种方式进行配置
- 自动配置
1. 在`配置页面`设置补全库本地存储目录
2. 选择/自定义一个源，点击`拉取并保存`即可

- 手动配置
1. 在vsode扩展用户配置页面自行设置

## 使用补全库
下面列出了针对特定语言的使用方案
### JavaScript && NodeJs
- 在对应语言页面 输入 `llse` 或 `lxl` 并回车，即可导入引用
- 在vscode中创建文件时带上后缀 `llse.js` 或 `ll.js` 或 `lxl.js` 即可自动引入

Tips: TypeScript同上

### Lua
**TODO**

# 控制台辅助
本扩展使用vscode内置 `Terminal` 在配置BDS路径之后实现以下功能
- 一键启动BDS控制台到vscode终端
- 快速加载当前插件
- 快速卸载当前插件
- 快速重载当前插件

# 自定义补全库(Deprecated)
推荐前往此处
[自带&官方库](https://github.com/LiteLScript-Dev/HelperLib/) 进行PR，而不是重复造轮子

如果您想要自定义源或库，请按照以下格式

1. 创建一个清单文件，类型为 `json`

```json
{
	"name": "MyLibrary",
	"source": "",
	"library": {
		"javascript": {
			"version": "1.0.0",
			"index": ".*/src/index.d.ts",
			"download_url": ""
		},
		"lua": {
			"version": "0.0.1",
			"src": "./api/",
			"download_url": ""
		}
	}
}
```

2.然后你可以上传到你的直连网站或者 github，
在本扩展的配置页面填入`yourdomain.com/manifest.json`

- javascript 下的 index.d.ts 为 api 索引文件
- lua 下的 src 为[sumneko.lua](https://github.com/sumneko/lua-language-server)的[Annotations](https://github.com/sumneko/lua-language-server/wiki/Annotations)

### 注意

1. `download_url`是必须的，如果没有，则不会自动下载
2. `download_url` 应该指向一个 zip 格式的压缩文件