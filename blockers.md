# 卡点记录

记录规则：卡住超过 30 分钟就记一条；报错必须贴原文，不要只写"报错了"。
未解决的条目，"怎么解决的"一栏写"未解决"，不要删行。

| 日期 | 卡点（报错/现象） | 试了什么 | 最后怎么解决的 | 耗时 |
|---|---|---|---|---|
| 2026-11-16 | 示例：`pip install xxx` 报 `SSL: CERTIFICATE_VERIFY_FAILED` | 换网络、确认代理 | 改用清华源 `-i https://pypi.tuna.tsinghua.edu.cn/simple` | 40 分钟 |
| 2026-11-16 | 从网页/聊天渲染视图复制 Markdown，`#`、`**`、缩进全变成 `\#`、`\*\*`、`&#x20;` | 检查首行发现整篇被转义 | `sed` 批量去转义；以后从代码块"复制"按钮取原文 | ~15 分钟 |
| 2026-11-16 | 把计划书复制成名为 `docs` 的文件，导致 `docs/` 目录建不出来 | 检查目录结构，发现 `docs` 是文件且无扩展名 | Windows 下文件与目录不能同名：先改名加 `.md` → `mkdir docs` → 移入 | ~10 分钟 |
| 2026-11-16 | Gitee 仓库镜像报 `webhook生成失败`，随后要求 GitHub 令牌授予 `admin:repo_hook` 权限 | 重试、查镜像列表、评估手动配 webhook | 放弃镜像，改本地双推（`git remote add gitee` + `git sync` 别名） | ~20 分钟 |

> 现状（2026-11-16）：GitHub `origin` + Gitee `gitee` 双远端，`git sync` 一键双推；Gitee 镜像功能未使用。
