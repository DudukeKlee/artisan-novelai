# Artisan · NovelAI 绘图工作台

一个单文件的前端绘图工作台，支持连接 `NovelAI` 接口，在浏览器里填写提示词、模型与生成参数，然后直接发起绘图请求。

## 功能

- 填写 `NovelAI Base URL` 与 `API Key` 后即可连接服务端
- 从 NovelAI 拉取模型列表，并自动过滤 `inpainting` 模型
- 支持正向 / 负向提示词、尺寸、输出格式、采样器、Noise Schedule、Steps、Scale、cfg_rescale、Seed、Anlas 预算
- 支持 `Variety+`
- 支持 `V4` 系列多角色构图，包含手动坐标与顺序控制
- 结果会直接显示在页面右侧，并提供下载链接
- 大部分输入会自动保存在浏览器 `localStorage` 中，刷新后仍可恢复

## 文件结构

```text
.
├── index.html
└── README.md
```

- `index.html`：主页面，包含样式、表单与全部逻辑
- `README.md`：项目说明文档

## 使用方法

1. 用浏览器打开 `index.html`
2. 填入你的 `NovelAI Base URL` 和 `API Key`
3. 选择模型、尺寸和其他参数
4. 输入英文提示词后点击「生成图像」
5. 生成完成后可直接预览并下载图片

## 注意事项

- 提示词只允许英文，不能包含中日韩字符或全角符号，否则请求会返回 `400`
- 尺寸必须是 `64` 的倍数
- `steps` 需要在 `1–28` 之间
- 负向提示词可留空
- 含 `inpainting` 的模型会被前端自动过滤
- 这是一个纯前端页面，不自带模型和后端服务，需要自行准备 NovelAI 接口
