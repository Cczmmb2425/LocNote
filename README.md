# LocNote

本地离线物品位置记录工具（纯前端单页应用）。

> 所有数据仅保存在使用者自己的浏览器本地（IndexedDB），**不会上传到任何服务器**。

## 🔗 在线体验

- 短链（推荐）：http://locnote.35n.me
- 稳定版（GitHub Pages）：https://cczmmb2425.github.io/LocNote/
- Beta 预览版：https://devfile.vip/preview/d3wy9rya

## 📱 界面预览

<p align="center">
  <img src="screenshots/01-cover.webp" width="300" alt="LocNote 封面">
</p>

<p align="center">
  <img src="screenshots/02-add-item.webp" width="300" alt="新增物品：拍照 + 文字 + GPS 记录">
  <img src="screenshots/03-security.webp" width="300" alt="本地加密：物品锁与备份密钥">
</p>

<p align="center">
  <img src="screenshots/04-manage.webp" width="300" alt="批量管理与位置历史记录">
  <img src="screenshots/05-theme.webp" width="300" alt="深浅色模式与主题色">
</p>

<p align="center">
  <img src="screenshots/06-try.webp" width="300" alt="立即尝试 LocNote">
</p>

## ✨ 功能

- 物品录入、照片上传、GPS 位置记录
- 多分类：家居 / 工具 / 证件 / 数码 / 衣物 / 药品 / 其他，支持自定义分类
- 单件物品独立密码锁 + 全局密码锁
- 加密备份、密钥导入恢复
- 批量加锁 / 改分类 / 删除，位置历史记录可追踪物品移动轨迹
- 拼音搜索快速检索
- 浅色 / 深色双模式、7 种主题色自由切换
- 首次打开新手引导（5 步高亮教程，可随时跳过）
- 版本更新提醒，「设置 › 关于 › 更新历史」可回看各版本改动
- 长期未备份提醒，通知设置统一管理更新与备份提醒
- 内置 Stable / Beta 通道入口，可切换体验预览版

## 📌 使用说明

1. 直接打开 `index.html` 即可使用。
2. 数据存在浏览器本地，无痕模式关闭标签页后数据会被清空。
3. 建议定期在「设置 → 备份」中导出备份文件保存。
4. 推荐使用系统浏览器（Chrome / Edge / Safari）打开，微信内置浏览器存储不稳定。

## 💬 反馈与建议

遇到 Bug 或有功能想法，欢迎通过以下任一渠道提交：

- 📝 [新增反馈（飞书表单）](https://dcnasf5dh4ky.feishu.cn/share/base/form/shrcnZeP5miZwmvu43pCjT0Csgb)
- 🔎 [查询反馈进度（飞书多维表格）](https://dcnasf5dh4ky.feishu.cn/share/base/query/shrcnGSDFcuij7Bof5sGPVGJjKF)
- 也可以在本仓库 [Issues](https://github.com/Cczmmb2425/LocNote/issues) 中选择对应模板提交。

## ⚠️ 说明

- 本工具为纯前端本地存储，**不提供云端多用户同步**；交换数据需通过导出的备份文件 + 密钥完成。
- 清理浏览器缓存、更换浏览器会导致本地数据丢失，只能依靠备份文件恢复。

## 📄 开源协议

[MIT License](LICENSE)
