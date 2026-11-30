# 改这个档案的规矩

> 只有要动文件时才读这一页。

## 一、改哪一页

| 情况 | 改 |
|---|---|
| 换了工作 / 换了设备 / 换了在做的事 | `profile/me.md`、`profile/tools.md` |
| 发现 AI 老是不按我的意思来 | `profile/preferences.md` |
| 觉得 AI 写的字不像我 | `profile/writing.md` |
| 想加一页新内容 | 新建 `profile/<小写连字符>.md`，并在 `README.md` 索引和 `AGENTS.md` 里各加一行 |

## 二、写权限

| 你的处境 | 做法 |
|---|---|
| 已经有写权限（用户给了 token，或本机已登录 gh） | 直接改文件并提交，只改相关条目；commit message 按第四节；推完回一句"已提交 `<commit 链接>`" |
| 只有读权限 | 先问用户要不要给写权限；不给就输出**整份文件内容**或 unified diff，第一行写路径和"整份替换 / 只改第 N 节" |
| 只能聊天 | 给一段他自己贴进网页编辑器的文本 |

要写权限时，按这个流程向用户要（不要自己猜 token）：

1. 让用户打开 `https://github.com/settings/personal-access-tokens`
2. 新建 fine-grained token：Resource owner 选 `q2yz7`；Repository access 只选 `ai-personal-profile`；Permissions → Contents = **Read and write**；Expiration 选 **7 days**
3. 用户把 token 发给你，只在本次会话里用
4. 改完、推完，提醒用户去同一页 Revoke

⚠ token 只能放在内存或临时文件里：**不写进仓库、不写进 commit message、不打印进日志、不写进 issue**。

## 三、写作规则

1. **只改相关条目**，不要重写整页，不要顺手"优化"别的段落
2. 保留表格结构；新增一行比改成一段好
3. 不确定的信息标"（待补）"或"待确认"，**不要替他编**
4. 结论变了不要删旧结论，在后面加 `→ 已改为……`，他需要看到演变
5. 改完在 `CHANGELOG.md` 最上面加一行：`- YYYY-MM-DD 一句话（改了哪个文件）`
6. 不写真实姓名、身份证、账号密码、API Key、完整序列号
7. 档案是给 AI 读的：**写完读一遍，检查有没有"AI 猜的"当成"他说的"**

## 四、commit 信息

```
profile: 补充写作风格的反例
profile: 更新设备
prefs: 明确不要列多个方案
docs: 简化索引
```
