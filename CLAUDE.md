# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码库中工作时提供指导。

## 项目概述

这是一个使用 Vue CLI 创建的 Vue.js 3 应用程序。这是一个标准的 Vue 项目，具有简单的结构，包含一个主要的 App 组件和一个 HelloWorld 组件。

## 开发命令

### 安装
- `npm install` - 安装项目依赖

### 开发
- `npm run serve` - 启动带热重载的开发服务器
- `npm run build` - 构建生产版本
- `npm run lint` - 代码检查并修复文件

### 项目结构
- `src/main.js` - 应用程序入口文件
- `src/App.vue` - 根 Vue 组件
- `src/components/HelloWorld.vue` - 示例组件
- `src/assets/` - 静态资源文件
- `public/` - 公共文件，直接提供服务

## 配置文件
- `package.json` - 项目依赖和脚本配置
- `vue.config.js` - Vue CLI 配置文件
- `babel.config.js` - Babel 转译配置
- `jsconfig.json` - JavaScript 配置，包含路径映射 (@/* -> src/*)
- `package.json` 中的 `.eslintConfig` - ESLint 代码检查配置

## 核心技术
- Vue.js 3 配合 Composition API
- Babel 用于 JavaScript 编译
- ESLint 用于代码检查
- Sass 用于样式支持

## 路径别名
项目使用 `@/` 作为 `src/` 目录的别名，在 `jsconfig.json` 中配置。

## 构建输出
生产版本构建文件生成在 `dist/` 目录中（构建过程中创建）。