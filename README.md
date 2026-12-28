# JEDIVISUAL for Photoshop

**插件版本 2.0.20**　·　[下载 CCX](https://github.com/coolioxt/JEDIVISUAL-Updates/releases/download/v2.0.20/JEDIVISUAL-2.0.20.ccx)　·　[更新记录](https://github.com/coolioxt/JEDIVISUAL-Updates/releases)　·　[备用下载](./dist/JEDIVISUAL-2.0.20.ccx)

## 安装与激活

适用于 Photoshop 23.3 或更高版本。部分工具对 Photoshop 版本和硬件另有要求。

1. 新用户或使用 2.0.18 及更早版本的用户，请下载上面的 CCX。保存工作并退出 Photoshop，双击 CCX，在 Creative Cloud 确认安装。覆盖升级无需先卸载。
2. 重新打开 Photoshop，在「插件 → JEDIVISUAL」打开面板。
3. 新电脑需要单独的有效授权码。同一电脑、同一系统用户的正常覆盖升级会沿用原有有效授权及到期时间。请勿在公开讨论区发布设备编号、授权码或服务密钥。

## 本地生图

在 Apple 芯片 Mac（macOS 15 或更高版本）上，进入「设置 → 本地模型 → 安装管理」安装或更新至引擎 2.0.1。返回模型库按需安装，或用「关联生图模型库」选择包含下表模型文件夹的上一级目录。关联不会移动文件，也不影响已有增强模型库。CCX 不含模型和运行时。

| 模型 | 下载大小约 | 用途 | 目录名 |
| --- | --- | --- | --- |
| FLUX.3 Image [klein] Q8 | 9.92 GB | 文生图、编辑、合成，最多 10 张输入图 | `flux-3-image-klein-mflux-q8` |
| Z-Image Turbo Q8 | 10.99 GB | 中文提示词、写实生成、单图引导 | `z-image-turbo-mflux-q8` |
| Z-Image ControlNet Union 2.1 Q8 | 另加 4.34 GB | 在 Turbo 上使用边缘、直线、深度或现有控制图 | `z-image-turbo-controlnet-union-2-1-mflux-q8` |
| MiniMax-H3-Image INT8 | 49.30 GB | 文生图、多图编辑，最多 16 张输入图 | `MiniMax-H3-Image-INT8` |

- 在「创作 → 本地生图」选择「新建文档」，或先在 Photoshop 中选区再点「选区编辑」。后者读取选区和周围画面，作为第 1 张输入图，结果以原选区为蒙版写入新图层。整图编辑请全选。深度引导另需 DA3。高分辨率或多张参考图会增加统一内存占用。
- 模型下载后，推理在本机完成。可选的 Qwen 提示词优化只向本机 127.0.0.1 的 8081 端口发送文字，需要自行运行兼容的 Qwen3.8-27B 服务。服务不可用时仍可手写提示词直接生成。面板仅在当前会话保留上一次本地结果，重要图片请及时另存。
- 使用三代 FLUX 和 MiniMax 前，请在各自的模型详情中分别查看并确认许可。商用出图、使用地域、审核及 AI 标识等要求以 [FLUX Kommunity](https://huggingface.co/black-forest-labs/flux-3-image-klein/blob/main/LICENSE.md)、[MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) 和 [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) 的原文为准。仅使用有权处理的素材。如需[反馈问题](https://github.com/coolioxt/JEDIVISUAL-Updates/issues/new)，请勿附带私人图片或凭据。

## 从插件内更新

点面板顶部版本号，或进入「设置 → 通用 → 软件更新」。启用每天自动检查后，面板运行期间会定期检查版本。发现新版本时，顶部会显示提示。可选择「明天提醒」或「跳过此版本」，手动检查可重新查看已跳过的版本。

请先完成正在运行的任务并保存文档。点「立即升级」，插件会下载并校验 CCX，在本机保存偏好设置，随后请求打开安装程序。请在 Creative Cloud 中确认安装，安装完成后重启 Photoshop，核对面板顶部的版本号。取消操作或下载失败时可重试。也可以保留 CCX 用于离线安装。

## 版本校验

插件通过 [channel.json](./channel.json) 获取版本、最低 Photoshop 版本、安装包大小、SHA-256 和中英文更新说明。安装前使用内置公钥验证签名。检查更新不会向 GitHub 发送文档、授权码、设备编号或 API 密钥。

MCP 连接器单独更新，详见 [JEDIVISUAL-MCP](https://github.com/coolioxt/JEDIVISUAL-MCP)。

