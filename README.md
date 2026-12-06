# mii · AI 生图（PWA）

把 [photo.html](../photo.html) 打包成可安装、可离线打开的 PWA：对接 OpenAI 兼容的图片接口，支持文生图、图生图、参考图、提示词预设和多套 API 地址 / Key 切换。

界面和交互与原版一致，只增加了应用清单、离线缓存、安装按钮和版本更新提示。

---

## 目录结构

```
index.html                 页面（样式与逻辑内联）
manifest.webmanifest       应用清单
sw.js                      Service Worker（离线缓存 / 版本更新）
assets/icons/              图标（192 / 512 / maskable / apple-touch / favicon）
.nojekyll                  让 GitHub Pages 原样发布
```

---

## 部署到 GitHub Pages

1. 新建仓库（免费账号需要 **Public**）
2. 把本文件夹里的全部文件上传到仓库根目录，保持 `assets/` 结构
3. 仓库 → **Settings → Pages** → Source 选 `Deploy from a branch` → `main` / `/ (root)` → Save
4. 等 1 分钟，打开 `https://<用户名>.github.io/<仓库名>/`
5. 手机浏览器打开后，用页面右上角的安装图标或浏览器菜单安装到主屏幕

> 必须是 http(s) 环境。直接双击 `index.html` 以 `file://` 打开时，Service Worker 不可用，且很多图片接口会因为 Origin 为 `null` 而拒绝请求。

本地预览：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

---

## 安装为 App

| 平台 | 操作 |
|---|---|
| iPhone / iPad（Safari） | 分享 → 添加到主屏幕 |
| Android（Chrome / Edge） | 页面右上角安装图标，或菜单 → 安装应用 |
| 桌面 Chrome / Edge | 地址栏安装图标，或页面右上角下载图标 |

安装后是独立窗口，顶部状态栏和底部安全区已经适配。

---

## 数据说明

- API 地址、Key、模型、尺寸、参考图设置、地址/Key 历史、模型历史、提示词预设都存在 `localStorage`
  - `ai-img-cfg-v2`：当前配置
  - `ai-img-hist-v1`：地址 / Key 配对、模型历史
  - `ai-img-preset-v1`：提示词预设
- **参考图与生成结果保存在 IndexedDB**（数据库 `mii-images`），下次打开自动恢复
  - 参考图最多 4 张；点缩略图右上角 `×` 会同时从本地删除
  - 生成图最多保留最近 30 张，更早的自动清理；结果区「清空」会删除全部已保存图片
  - 生成图优先存成 Blob；远程 URL 会先存链接再尝试抓成本地文件，抓取失败时依赖原链接，链接过期后可能失效
- 提示词会随图片记录一起保存，用于恢复后的标题和预览
- Key 明文保存在本机浏览器；公用设备上不建议保存
- 换域名后 localStorage 和 IndexedDB 都不互通，旧数据需要重新导入或重填
- 卸载 PWA、清理网站数据、系统存储空间紧张时，本地图片仍可能被系统清理

## 网络与接口

- 纯前端请求，接口必须允许浏览器跨域（CORS）
- 地址、Key、模型可在设置里保存多套，点「API 地址」右侧箭头成套切换
- 连接检查走 `GET /models`；接口不支持时可以跳过，直接生成
- 生图超时 180 秒，没有取消按钮

---

## 保存图片

- Android / 桌面：点图片右下角的下载按钮直接保存
- iPhone / iPad：base64 结果会调起系统分享面板，选「存储图像」；远程 URL 结果会打开大图，长按图片 →「存储到照片」
- iOS 主屏幕 App 没有浏览器下载管理器，所以不走 `<a download>`，这是系统限制

---

## 更新版本

改完文件后把 `sw.js` 里的 `VERSION` 改一下（例如 `v1.0.1`）再推送。已经打开过的用户会看到底部「发现新版本 → 刷新」。

---

## 许可

MIT，见 [LICENSE](LICENSE)。
