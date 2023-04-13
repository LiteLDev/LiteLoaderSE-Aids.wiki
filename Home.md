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

- 在对应语言页面 输入 `llse`或 `ll`或 `lls` 或 `lxl` 其中之一并回车，即可导入引用
- 在vscode中创建文件时的后缀前带上 `llse.` 或 `ll.` 或 `lxl.` 即可自动引入

## 注意事项

- `TypeScript`需要手动转换为`JavaScript`才可被ll加载
- `Python` 需要使用`pip`或在`配置页面`正确安装补全库

# 控制台辅助

本扩展使用vscode内置 `Terminal` 在配置BDS路径之后实现以下功能

- 一键启动BDS控制台到vscode终端
- 快速加载当前插件
- 快速卸载当前插件
- 快速重载当前插件