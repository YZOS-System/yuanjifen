# 元积分 · 小学生分数本

一个**纯前端、无后端**的家庭积分应用。数据默认存在浏览器本地（localStorage），
可选通过 **GitHub Gist** 实现多设备自动同步。配合 Netlify 静态托管部署。

## 目录结构
```
/
├── index.html     # 网页本体（含全部样式与逻辑）
├── netlify.toml   # Netlify 配置：把 GitHub API 转发成同源，规避跨域
└── README.md      # 本说明
```

## 部署（GitHub + Netlify）
1. 把这三个文件上传到仓库**根目录**。
2. Netlify → Add new site → Import an existing project → 选中本仓库。
3. Build command **留空**，Publish directory 填 `.` → Deploy。

## 主要功能
- 多成员（多个孩子）独立计分、积分、等级、连续打卡
- 自定义加分项 / 扣分项，支持「每日上限」防刷
- 连续打卡天数提供加分倍率（上限 +100%）
- 等级体系：按累计获得的总积分自动升级，带进度条
- 奖励兑换清单，兑换自动扣分并记录
- 操作流水 + 一键撤销上一步 + 近 7 天柱状统计
- 导出 / 导入 JSON 备份（不依赖任何网络，最稳的兜底）
- GitHub Gist 同步：新建同步本 / 绑定已有 / 连通自检 / 立即同步 / 自动同步

## 同步配置（可选）
- 令牌（二选一）：
  - Fine-grained PAT：Permissions → **Gists → Read and write**
  - Classic PAT：勾选 **gist** scope，建议 No expiration
- 打开网页 → 我的 → 云端同步 → 粘贴令牌 → 「新建同步本」，记下自动填好的 Gist ID。
- 换设备：粘贴同一令牌 + 同一 Gist ID → 立即同步。
- 令牌**只存在本机浏览器**，不会上传到除 GitHub 之外的任何地方。

> 注意：Netlify redirect 代理外部 API 偶发 502，首次配置后请务必点一次「连通自检」。
> 若自检失败，使用「导出 / 导入备份」迁移数据即可，功能不受影响。

## 安全提醒
令牌等同密码，**切勿发群、截图或写进仓库**。万一泄露，立即到
GitHub → Settings → Developer settings → Tokens → Revoke 撤销后重新生成。
