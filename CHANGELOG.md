# 更新日志

> 新的在最上面。格式：`- YYYY-MM-DD 一句话（改了哪个文件）`

- 2026-12-09 修矛盾：repo-rules 去掉对已删除 AGENTS.md 的引用、写权限改为 MCP 优先（不再向用户要 token）、新增「改完自查」；preferences 的例外补上 how-to-work 第 7 条（可一键回退的小改动免问）（docs/repo-rules.md、profile/preferences.md）
- 2026-12-09 干活规程改为按本机实测重写：瓶颈是内存（可用 1.7 G、swap 已用 2.6 G）不是磁盘；列四个丢了要重装的资产（SDK、aapt2 qemu 方案、Gradle、debug.keystore）；固定构建参数与耗时；/sdcard 为唯一对外出口；手表无 root 说明（profile/workspace-rules.md）
- 2026-12-09 新增「维护这套档案」四档（实时 / 交付点 / 沉淀 / 结项）与三铁律，加作者会话例外；界面验证改为「先自渲染出图，真机只验手感和性能」（profile/workspace-rules.md）
- 2026-12-08 整仓去冲突：README 协作方式改为指向 how-to-work、第 2 条改「1 个推荐」、7/9/10 加适用范围、补文件索引；preferences 去掉「硬性·优先级最高」并补「看懂优先」和「不舒服」释义；me 边界改为「验收准但不爱当测试员」；writing 补「简洁的前提是看得懂」（README.md、profile/preferences.md、profile/me.md、profile/writing.md）
- 2026-12-08 新增「怎么跟我干活」七条：你看着办=提一版给我评、标明推荐、一次一事、别让我当测试员、简洁以看懂为前提、何时可以不问（profile/how-to-work.md）
- 2026-12-08 删除昵称（profile/me.md）
- 2026-12-03 tools.md 新增「手机端开发环境（实测）」：Termux/Ubuntu、SDK、aapt2 qemu、Gradle、构建与侧载步骤（profile/tools.md）
- 2026-12-03 修正设备：本人没有 PC，删除 Windows 电脑，补充「全部操作在手机/平板完成」（README.md、profile/me.md、profile/tools.md）
- 2026-12-03 其余文件对齐 README：me.md 更新现状与边界、preferences 删重复章节、tools 补构建环境、AGENTS 索引加 README 与复盘（profile/me.md、profile/preferences.md、profile/tools.md、AGENTS.md）
- 2026-12-03 README 定稿：工作准则 10 条 + 协作方式 + 表述习惯 + 交付标准 + 行为红线（与 AGENTS.md 分层）+ 项目复盘摘要（README.md）
- 2026-12-03 复盘按「工作准则」重写：根因/定义偏差/二阶影响/反方校验/接手成本/沉淀（docs/复盘-dsh-lite.md）
- 2026-12-03 合作档案定稿：加「核心思考与协作规则（最高指导原则）」10 条与降维沟通说明；正文沿用直白版（README.md、README.draft.md 删除）
- 2026-12-03 重写合作档案首页：换成大白话、加「跟我干活是什么样」与三个例子；硬规则未动（README.md）
- 2026-12-03 改为「合作档案」：标题与定位调整，新增 dsh-lite 失败复盘与索引（README.md、docs/复盘-dsh-lite.md）
- 2026-12-02 补项目与手表：新增 dsh-lite 项目、两块手表设备、vibe coding 协作规则与界面审美偏好吗（README.md、profile/me.md、profile/tools.md、profile/preferences.md）
- 2026-11-30 修规则冲突：先问清再动手写进 AGENTS.md 与 README 30 秒版，统一偏好页措辞；设备去掉「本机」并注明不是你的运行环境；新增写权限流程（AGENTS.md、README.md、profile/preferences.md、profile/me.md、profile/tools.md、docs/repo-rules.md）
- 2026-11-28 移除刷机与常用工具；设备改「已有设备」并加本机 vivo V2507A；偏好新增「新任务流程」（profile/me.md、profile/tools.md、profile/preferences.md）
- 2026-11-28 补设备现状：Vector 2.2 + Zygisk Next + InxLocker/InstallerX 已接管安装器；反问规则加"档案里已有的别再问"（profile/tools.md、profile/preferences.md）
- 2026-11-28 改为公开仓库：任何 AI 可直接读链接（Settings → visibility）
- 2026-11-28 上线：私有仓库 q2yz7/ai-personal-profile，占位符换成真实用户名（README.md、prompts.md）
- 2026-11-28 填档案：身份学生、暂无固定项目、不使用本地编辑器（README.md、profile/me.md、profile/tools.md）
- 2026-11-28 收缩范围：只做"个人档案"（我是谁 / 偏好 / 写作 / 工具），移除刷机笔记、项目卡和模板——那些是"我做过的事"，不是"我是谁"（全仓库）
- 2026-11-28 瘦身：AGENTS.md 改成"默认不读、按需读"，详细规则移到 docs/repo-rules.md（AGENTS.md、docs/repo-rules.md）
- 2026-11-28 建档（README.md、AGENTS.md、profile/）
