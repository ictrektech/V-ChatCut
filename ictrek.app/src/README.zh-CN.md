# V-ChatCut

从旧版升级时保留原存储，并显式选择原后端对应的标准 Profile。`amd-with-cuda` → `amd-cuda`、`amd-without-cuda` → `amd-cpu`、`arm-with-cuda` → `arm-cuda`、`arm-without-cuda` → `arm-cpu`、`l4t` → `jetson-orin`、`thor-spark` → `jetson-thor`。 旧 `thor-spark` 在已报告 Spark 设备标识的节点上可选 `dgx-spark`。 API 升级显式传入新 `profiles`，回退时选回旧版本对应选项。应用 API 保持一致。

在 VOS 的「应用管理 → 应用抽屉 → V-ChatCut」分组中打开「API 文档」。

安装后从 VOS 顶层导航的 **V-ChatCut** 入口打开应用。

V-ChatCut 是本地优先、Agent 驱动的多轨视频编辑器，支持素材管理、字幕、动效、智能分析、媒体生成和视频导出。

## Profile

安装时必须且只能选择一个 profile。VOS 会按宿主机 `/etc/vos/caps/*.yaml` 中的 `arch`、`software: cuda` 和 `device-type` 做兼容性预检；通用 ARM64 使用 `device-type: generic`，L4T 设备使用 `l4t` 或 `jetson`，Thor / Spark 设备使用 `thor-spark` 或 `thor`。不匹配的 profile 会在安装页置灰。无 CUDA profile 是 CPU fallback，因此只要求对应 CPU 架构。

- `amd-with-cuda`：AMD64 NVIDIA CUDA，使用 NVENC 和 GPU 渲染，失败时自动回退软件编码。
- `amd-without-cuda`：AMD64 CPU，使用软件渲染和 libx264。
- `arm-with-cuda`：通用 ARM64 NVIDIA CUDA，启用硬件编码探测。
- `arm-without-cuda`：ARM64 CPU，使用软件渲染和 libx264。
- `l4t`：Jetson / L4T，启用 NVIDIA runtime 和硬件编码探测。
- `thor-spark`：NVIDIA Thor / Spark，启用 NVIDIA runtime 和硬件编码探测。

前端只构建 AMD64 和 ARM64 两种镜像；所有 ARM64 后端 profile 复用 ARM64 前端镜像。

Agent、视觉、图片、视频、配音和字幕转写均可使用当前 VOS 账户的 V-Scheduler 模型。视频设置只列出声明 `videos/generations` 的模型；上游凭据和模型配置仍由 V-Scheduler 管理。

## 数据

V-ChatCut 使用 VOS OIDC Fastpath 验证当前用户，并以不可变的 OIDC `sub` 建立用户目录。每个用户的工程、上传素材、设置、生成任务和导出状态分别保存在 `data/users/<用户哈希>/` 下；浏览器 localStorage、sessionStorage 和 IndexedDB 也按同一身份分区。切换 VOS 用户不会复用上一用户的数据。

VOS 中工程和素材目录由应用映射自动管理，设置页不会向普通 VOS 用户提供本地路径修改入口。

旧版共享在 `data/` 根目录的数据不会自动向所有用户开放。VOS 管理员可显式调用 `POST /api/auth/claim-legacy-data` 将旧工程和媒体认领到自己的用户目录；目标已有数据时接口会拒绝，成功后需要重启应用。

### 导入媒体

- **本机与手机**：素材通过浏览器上传或手机扫码传入，统一保存到应用私有目录。
- **VOS 存储 / Samba**：VOS exposed 是应用级视图，多用户模式默认不开放。只有挂载内容是所有用户均可访问的公共素材库时，管理员才可开启「共享 VOS 授权目录」。
- **WebDAV**：管理员可提供地址默认值；每个 VOS 用户在「设置 → 素材 · 转写 → 远程素材 → WebDAV」填写自己的用户名和密码，并可点击「测试连接」验证根目录可访问。
- **AI 相册**：同一 VOS 内会先尝试通过当前登录用户的 OIDC token 访问 `com.ictrek.ai-album`；如果 AI 相册 API 返回 401，或连接独立 Immich，每个 VOS 用户在「设置 → 素材 · 转写 → 远程素材 → AI 相册」填写自己的 API Key，并可点击「测试连接」验证鉴权。

外部素材可在导入弹窗中预览。点击「导入」只会复制到「我的素材」素材库，不会自动放入当前时间线；需要剪辑时再从素材库拖入或通过素材库操作加入时间线。外部素材导入后均转为 V-ChatCut 管理的 `/media/uploads/` 素材，因此取消目录授权、WebDAV 离线或相册文件变化不会破坏已经导入的工程，但会额外占用应用存储空间。

### 工程包

项目页可导出和重新导入 `.ccproj`。工程包包含剪辑工程数据和工程引用的本地上传媒体；外部素材在导入 V-ChatCut 后也会随包。当前单个随包媒体上限为 512 MiB，缺失、空文件或超过上限的素材会在导出完成提示中列出。

## 性能

CUDA profile 会优先探测 NVIDIA NVENC。硬件编码器或驱动不可用时，V-ChatCut 会回退到 libx264，任务仍可完成但速度较慢。

## V-Scheduler 迁移

模型入口统一使用 `http://v-scheduler:8080`，以当前 VOS 用户身份读取 `/api/v1/models` 返回的可见模型与 `endpoints`。打开设置中的 V-Scheduler 页面时自动读取模型，可点击「刷新模型」重新读取；显式 endpoint 优先；内置模型的 endpoint 为空时，按网关相同的已声明能力映射筛选，不按模型名称猜测，完全未声明接口和能力（如云端模型 API 的直通模型）按网关兜底仅可用于对话，`kind=embedding` 除外；未声明能力的模型不会出现在图片、视频、配音、转写、音乐列表中。对话使用 `chat_completions`，图片、视频、配音、转写、音乐分别使用对应的生成接口。上游地址和密钥继续只在 V-Scheduler 配置。

升级保留已有模型、音色、默认厂商、工程和用户目录；持久化的 `vrouter` provider ID、`LLM_VROUTER_*` 和 `V_ROUTER_*` 键作为兼容存储格式保留，不再连接旧 V-Router。已保存但不再可见或未声明所需 endpoint 的模型不会被自动清空，应刷新后选择当前可用模型。回滚无需改写配置。

## 离线启动与存储

离线启动需要本机已缓存所选平台的镜像，且原存储已挂载并可写。应用会自动重建临时运行目录。请保留数据中的隐藏文件 .vos-volume-id。若日志出现 VOS storage not ready，请恢复原存储和标记后重新启用应用。离线时依赖外网的功能仍需联网。API、端口和认证方式保持不变。 首次启动中断后，若数据目录里只有空的 .vos-volume-id，且独立校验文件尚未生成，应用会在下次启动时自动恢复。若已有其他数据或校验文件不匹配，请保留现场并核对原存储卷，切勿删除标记。
