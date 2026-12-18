<div align="center">

<img src="assets/icon/app_icon.png" width="110" alt="AppHub" />

<h1>AppHub · 应用商城</h1>

<p><strong>基于 Flutter 构建的全平台应用商城客户端</strong></p>

<p>支持 Android、iOS、macOS、Windows、Linux 与 Web，提供分类发现、版本历史、评分评论、一键安装管理与内置平台 AI 对话能力。</p>

<p>
  <a href="https://github.com/caixy-plus/app-market/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/app-market?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Web-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Flutter_%2B_Provider_%2B_Dio-02569B?style=flat-square" alt="Flutter + Provider + Dio" />
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a>
</p>

</div>

---

## 核心亮点

- **应用分类浏览与搜索** — 支持按分类探索、关键词实时搜索以及多维度排序筛选。
- **应用详情、评分与评论** — 展示完整应用介绍、评分统计、历史版本记录，并支持对已安装应用发表评价。
- **一键安装与本地管理** — 集成文件下载与系统安装唤起能力（`open_filex`、`permission_handler`）。
- **无感认证与自动 Token 续期** — 完整登录注册与个人中心流程，基于 Dio 拦截器在收到 `401` 时自动刷新 Access Token。
- **内置平台 AI 对话** — 接入统一平台大模型 API，方便用户直接在商城内咨询与发现应用。

---

## 下载与安装

多端预编译产物发布在 [GitHub Releases](https://github.com/caixy-plus/app-market/releases)：

| 平台 | 安装包格式 | 下载入口 |
| :--- | :--- | :--- |
| **Android** | `.apk`（`app-market-android.apk`） | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **macOS** | `.dmg`（`app-market-macos.dmg`） | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **Windows**（x64） | `.msi`（`app-market-windows.msi`） | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **Web** | 静态构建 `.zip`（`app-market-web.zip`） | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |

---

## 快速上手

### 从源码运行（`Flutter 3.19+`、`Dart ^3.10.1`）

```bash
# 1. 克隆仓库并安装依赖
git clone https://github.com/caixy-plus/app-market.git
cd app-market
flutter pub get

# 2. 如需对接自建后端，请修改 lib/config/app_config.dart

# 3. 启动对应平台客户端
flutter run              # 自动选择可用设备
flutter run -d macos     # 或 android | ios | windows | chrome
```

> [!TIP]
> 在 [`lib/config/app_config.dart`](lib/config/app_config.dart) 中可自定义后端 `baseUrl`、连接与接收超时以及默认分页大小。

---

## 开发者参考

<details>
<summary><b>技术栈与目录结构</b></summary>

- **框架**：Flutter（`Dart ^3.10.1`）
- **状态与网络**：`provider`、`dio`（支持 Refresh Token 自动续期）
- **缓存与动效**：`shared_preferences`、`cached_network_image`、`shimmer`

```text
app-market/
├── lib/
│   ├── api/               # api_client.dart（Dio 封装与自动续期）与 mock_data.dart
│   ├── config/            # app_config.dart（API 地址与超时配置）
│   ├── models/            # 应用、用户、评价与分类数据模型
│   ├── providers/         # Provider 状态管理层
│   └── screens/           # 首页、应用列表、详情、登录、个人中心与 AI 对话页
├── test/                  # 单元测试与 Widget 测试
└── integration_test/      # Flutter 集成测试
```

</details>

<details>
<summary><b>构建与测试命令</b></summary>

```bash
# 构建发布产物
flutter build apk --release
flutter build ios --release
flutter build macos --release
flutter build windows --release
flutter build web --release --no-web-resources-cdn

# 运行测试
flutter test
flutter test integration_test/app_test.dart
```

</details>

---

## 社区反馈

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/app-market/issues) · [Releases](https://github.com/caixy-plus/app-market/releases)
- 欢迎通过 Issue 和 Pull Request 参与贡献！
