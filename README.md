# JEDIVISUAL for Photoshop

**插件版本 2.0.30**　·　[下载 CCX](https://github.com/coolioxt/JEDIVISUAL-Updates/releases/download/v2.0.30/JEDIVISUAL-2.0.30.ccx)　·　[更新记录](https://github.com/coolioxt/JEDIVISUAL-Updates/releases)　·　[备用下载](./dist/JEDIVISUAL-2.0.30.ccx)

## 2.0.30 更新内容

- 在「设置 → API 密钥 → Magnific」登录账号，浏览器授权后点「结果保存到」选择或新建项目和文件夹。默认使用个人项目。切换仅影响后续提交，任务记录会显示目标路径。
- 选择 Magnific 后，选区、参考图和蒙版直传 Magnific，按账号套餐和积分结算。输入素材和结果使用同一位置，共享项目成员可能有权查看。旧 API 密钥保留给历史任务。在线提示词改写仍独立使用 Kie.ai。
- GPT Image 2.6、FLUX.3.1 Image 和 Grok Imagine 2 可通过 Magnific 生成。蒙版精修支持原生替换与移除。增强新增分层 PSD、去背景、云端深度图、定向打光和经典放大。智能分层归档未确认时，请核对云端结果，无需重新生成。
- 提示词改写的选区和本地参考图预览支持长边 2048 像素。本地 Qwen4 用户请更新至引擎 2.0.6，已有模型可继续使用。
- 本地 MCP 可在「设置 → MCP」更新至 [2.0.11](https://github.com/coolioxt/JEDIVISUAL-MCP/releases/tag/v2.0.11)，然后重启对应客户端。单独使用 Magnific 无需安装本地连接器。

## 安装与激活

适用于 Photoshop 23.3 或更高版本。部分工具对 Photoshop 版本和硬件另有要求。

1. 新用户或使用 2.0.18 及更早版本的用户，请下载上面的 CCX。保存工作并退出 Photoshop，双击 CCX，在 Creative Cloud 确认安装。覆盖升级无需先卸载。
2. 重新打开 Photoshop，在「插件 → JEDIVISUAL」打开面板。
3. 新电脑需要单独的有效授权码。同一电脑、同一系统用户的正常覆盖升级会沿用原有有效授权及到期时间。请勿在公开讨论区发布设备编号、授权码或服务密钥。

## 本地生图、修改与提示词优化

在 Apple 芯片 Mac（macOS 15 或更高版本）上，进入「设置 → 本地模型」安装或更新至引擎 2.0.6。按用途选择「生图修改」「提示词」「画质增强」或「深度法线」。生图和提示词模型可以按需下载，也能用「生图修改 → 关联已有目录」选择包含下表模型文件夹的上一级目录。关联不会移动文件，也不影响已有增强模型库。CCX 不含模型和运行时。

| 模型 | 下载大小约 | 用途 | 目录名 |
| --- | --- | --- | --- |
| FLUX.3 Image [klein] Q8 | 9.92 GB | 文生图、编辑、合成，最多 10 张输入图 | `flux-3-image-klein-mflux-q8` |
| Z-Image Turbo Q8 | 10.99 GB | 中文提示词、写实生成、单图引导 | `z-image-turbo-mflux-q8` |
| Z-Image ControlNet Union 2.1 Q8 | 另加 4.34 GB | 在 Turbo 上使用边缘、直线、深度或现有控制图 | `z-image-turbo-controlnet-union-2-1-mflux-q8` |
| MiniMax-H3-Image INT8 | 49.30 GB | 文生图、多图编辑，最多 16 张输入图 | `MiniMax-H3-Image-INT8` |
| Qwen4-35B-A3B MLX 4-bit | 32.18 GB | 本地提示词改写、看图写词 | `Qwen4-35B-A3B-4bit` |

### 按选区修改

1. 先在 Photoshop 框选要改的部分，整图修改请全选。进入「修改 → 本地 AI」，选择模型。「仅选区」读取选区外接矩形，「含周边」会多取参考画面。点「预览选区」核对取景和白色可修改范围。结果写入新图层，沿用提交时的原始选区蒙版，保留孔洞和羽化。蒙版校验失败会撤销这次写入，可另开新文档取回原始结果。需要新建文档时走「创作 → 本地生图」。
2. 用 Z-Image Turbo 微调质感时先试「轻微」，换材质或光线可提高到「适中」或「大胆」。固定种子再比较各档效果。
3. 需要保留布局时选择 ControlNet。用「建筑直线」引导墙线和窗框，用「物体轮廓」引导产品或家具。「空间深度」另需 DA3。若已有处理好的结构图，可选「控制图」。点「预览控制图」不会写入文档。直线和轮廓可以先调线条密度，再调引导强度。生成时会重新读取画面，结构可能有偏差。
4. 在 Z-Image 或 ControlNet 的单图模式下，可写下改动再点「看图写词」，由 Qwen 结合原图描述目标画面。留空可先描述原图。已处理的控制图不参与识图。核对文字后再生成。高分辨率和多张输入会增加统一内存占用，重要结果请及时另存。
5. 修改时默认「跟随选区」。也可以手动选比例，按界面显示的实际像素生成。短边至少 256 像素，宽高均按 32 像素对齐。512 档最长宽高比为 2:1，1K 及以上支持到 3:1，竖图同理。仅 H3 提供 4K 档。比例不匹配时补边，原选区范围保持不变。
6. 本地生图和修改的顶部进度条显示整体百分比。准备阶段占 0–10%，采样按实际完成步数从 10% 推进到 90%，解码、保存和写回占最后 10%。Photoshop 写入成功后才显示 100%。进度只随任务回报更新，单步耗时较长时会保持原值。FLUX.3、Z-Image Turbo 和 ControlNet 需要引擎 2.0.3 或更高版本才能显示采样步数。MiniMax H3 Image 需要引擎 2.0.4 或更高版本，旧引擎仍可生成，但只能显示阶段。

### 本机优化提示词

- 在「设置 → 本地模型 → 提示词」按需下载 Qwen4-35B-A3B，或用「关联已有目录」选择 Qwen4 模型文件夹的上一级目录。引擎 2.0.3 支持 Qwen4。原有本地改写偏好会切换到 Qwen4，升级保留磁盘上的旧权重。该模型独立可选，手写提示词不需要安装它。
- 展开「优化提示词」，选「本地 → Qwen4-35B-A3B」。可只用文字，也可读取选区及本地参考图，合计最多 4 张。网络链接请先移除或关闭「参考图」。创意放大的「识图填词」也可切换到 Qwen4。本机改写无需 API 密钥，不会上传图片或回退到云端。后续在线生图、修图或放大仍使用各自的服务。
- 本地生图页的「优化 · Qwen4」只处理文字，优先使用已安装或关联的模型。没有找到模型时，保留对本机 127.0.0.1 端口 8081 的 Qwen4-35B-A3B 文字服务支持。
- 使用三代 FLUX 和 MiniMax 前，请在各自的模型详情中分别查看并确认许可。商用出图、使用地域、审核及 AI 标识等要求以 [FLUX Kommunity](https://huggingface.co/black-forest-labs/flux-3-image-klein/blob/main/LICENSE.md)、[MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) 和 [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) 的原文为准。仅使用有权处理的素材。如需[反馈问题](https://github.com/coolioxt/JEDIVISUAL-Updates/issues/new)，请勿附带私人图片或凭据。

## 从插件内更新

点面板顶部版本号，或进入「设置 → 通用 → 软件更新」。启用每天自动检查后，面板运行期间会定期检查版本。发现新版本时，顶部会显示提示。可选择「明天提醒」或「跳过此版本」，手动检查可重新查看已跳过的版本。

请先完成正在运行的任务并保存文档。点「立即升级」，插件会下载并校验 CCX，在本机保存偏好设置，随后请求打开安装程序。请在 Creative Cloud 中确认安装，安装完成后重启 Photoshop，核对面板顶部的版本号。取消操作或下载失败时可重试。也可以保留 CCX 用于离线安装。

## 版本校验

插件通过 [channel.json](./channel.json) 获取版本、最低 Photoshop 版本、安装包大小、SHA-256 和中英文更新说明。安装前使用内置公钥验证签名。检查更新不会向 GitHub 发送文档、授权码、设备编号或 API 密钥。

MCP 连接器单独更新，详见 [JEDIVISUAL-MCP](https://github.com/coolioxt/JEDIVISUAL-MCP)。

