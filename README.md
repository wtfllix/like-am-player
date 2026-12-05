# Apple Music Like Lyric Video Template

一个用于本地歌词视频预览和录屏的前端模板，基于 React + Vite + TypeScript。


<img width="600" alt="image" src="https://github.com/user-attachments/assets/525c68f0-5b2c-4f40-94bd-09f6b054ce52" />

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5fae371c-82bb-402d-a732-d5a732a624b7" />


它不是完整播放器产品，更适合这样使用：

- 导入一首歌的音频、歌词、封面
- 在浏览器里预览 Apple Music 风格歌词效果
- 微调字体和歌词延时
- 全屏后用系统录屏或 OBS 输出视频

## 适合谁

如果你想快速做一支单曲歌词视频，这个项目会比较合适：

- 不需要后端
- 不需要数据库
- 本地素材即可开始
- 可以先用 Demo 跑通流程，再替换成自己的歌

## 快速开始

线上体验：[Apple Music like player](https://wtfllix.github.io/like-am-player/)

```bash
npm install
npm run dev
```

默认开发地址：

```bash
http://localhost:5173
```

生产构建：

```bash
npm run build
```

本地预览构建结果：

```bash
npm run preview
```

## 使用方式

打开页面即可播放内置 Demo。要使用自己的素材，进入「素材管理」，填写歌曲信息并分别选择音频、歌词和封面。

在「画幅与布局」切换横屏或竖屏，按 `C` 打开「歌词同步与样式」，按 `F` 进入全屏以便录屏。「封面生成」支持单独下载 PNG。

素材与设置仅在当前页面会话中保留。「素材管理」可恢复 Demo 素材与默认设置。

## 支持内容

- 歌词格式：`.lrc`、`.yrc`、`.qrc`、`.lys`、`.eslrc`、`.ttml`
- 字体切换：标题字体、歌词字体
- 本地字体上传
- 歌词整体延时微调
- 全屏播放录制

如果你只是想尽快出片，建议优先使用 `.lrc`。

## 快捷键

- `Space`：播放 / 暂停
- `C`：打开 / 关闭配置面板
- `F`：进入 / 退出全屏
- `Esc`：关闭配置面板

## 技术栈

- React 18
- Vite 5
- TypeScript
- `@applemusic-like-lyrics/react`
