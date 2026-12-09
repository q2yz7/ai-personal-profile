# 修改档案规则

## 一、改哪一页

| 想加一页新内容 | 新建 `profile/<小写连字符>.md`，并在 `README.md` 的「索引」表里加一行 |

> 仓库里没有 `AGENTS.md`。本地 `~/.agents/AGENTS.md` 只是一行地址，指向本仓库，不需要改它。

## 二、写权限

| 你的处境 | 做法 |
|---|---|
| **连了 GitHub MCP（最优先）** | 直接用 MCP 的 `create_or_update_file` 提交，不需要 token。改前先取文件当前 SHA |
| 本机已登录 gh / 有 token | 直接改文件并提交，只改相关条目；commit message 按第四节；推完回一句"已提交 `<commit 链接>`" |
| 只有读权限 | 先问用户要不要给写权限；不给就输出**整份文件内容**或 unified diff，第一行写路径和"整份替换 / 只改第 N 节" |
| 只能聊天 | 给一段他自己贴进网页编辑器的文本 |

已经有 MCP 就**不要再向用户要 token**。MCP 用不了时，才按下面这套要（不要自己猜 token）：

1. 让用户打开 `https://github.com/settings/personal-access-tokens`
2. 新建 fine-grained token：Resource owner 选 `q2yz7`；Repository access 只选 `ai-personal-profile`；Permissions → Contents = **Read and write**；Expiration 选 **7 days**
3. 用户把 token 发给你，只在本次会话里用
4. 改完、推完，提醒用户去同一页 Revoke

⚠ token 只能放在内存或临时文件里：**不写进仓库、不写进 commit message、不打印进日志、不写进 issue**。

⚠ 别让用户把 token 贴在聊天里。贴过的立刻去 Revoke。

## 三、写作规则

1. **只改相关条目**，不要重写整页，不要顺手"优化"别的段落
2. 新增一行比改成一段好
3. 不确定的信息标"（待补）"或"待确认"，**不要替他编**
4. 结论变了不要删旧结论，在后面加 `→ 已改为……`，他需要看到演变
5. 改完在 `CHANGELOG.md` 最上面加一行：`- YYYY-MM-DD 一句话（改了哪个文件）`
6. 不写真实姓名、昵称、身份证、账号密码、API Key、完整序列号
7. 档案是给 AI 读的：**写完读一遍，检查有没有"AI 猜的"当成"他说的"**

## 四、commit 信息

```
profile: 补充写作风格的反例
profile: 更新设备
prefs: 明确不要列多个方案
docs: 简化索引
```

## 五、改完自查

1. 引用的文件名是否都存在（没有死链）
2. 有没有和别处规矩打架（尤其 `how-to-work.md` 与 `preferences.md`）
3. 改动是不是"这一次"被写成了"我总是"——举不出两个场合的例子就别写进档案
