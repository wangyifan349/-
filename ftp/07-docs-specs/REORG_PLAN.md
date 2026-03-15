# `github.com/wangyifan349/ftp` 目录整理方案（先确认分类，再移动）

你说得很对：先把“分类规则 + 初步归类”确定，再真正移动文件最稳妥。

下面是我建议你先确认的一版 **V2 分类方案**。

---

## 1. 顶层分类（你先确认）

```text
ftp/
├── 01-web/                # 网站、前端页面、后台管理 UI、静态站点
├── 02-cloud-drive/        # 云盘核心功能：上传/下载/预览/同步/存储
├── 03-bot-automation/     # 机器人与自动化：聊天机器人、定时任务、爬虫、通知
├── 04-crypto-security/    # 加密与安全：加解密、签名、认证、密钥、权限
├── 05-shared-components/  # 被多个项目复用的公共模块、SDK、工具库
├── 06-infra-scripts/      # 部署脚本、运维脚本、初始化脚本、数据迁移脚本
├── 07-docs-specs/         # 文档、设计稿、接口说明、流程图、说明书
├── 08-archive-legacy/     # 历史版本、废弃实验、旧实现
└── 99-inbox-unsorted/     # 暂时无法判断归类的内容（待人工确认）
```

> 规则：新内容不允许直接放在仓库根目录。

---

## 2. 每类内部结构统一（避免再次变乱）

每个业务类目录尽量统一如下：

```text
<category>/
├── apps/          # 可独立运行项目
├── libs/          # 该分类内可复用模块
├── examples/      # 演示或样例
└── README.md      # 本目录放置范围和边界说明
```

---

## 3. 你的内容如何“先粗分”（初步建议）

按你提供的类型，建议先这样分：

- **网页相关** → `01-web/apps/`
- **云盘功能/服务端** → `02-cloud-drive/apps/`
- **机器人、自动任务** → `03-bot-automation/apps/`
- **加密算法、认证授权、安全模块** → `04-crypto-security/apps/` 或 `libs/`
- **多个项目都在用的工具函数** → `05-shared-components/libs/`
- **shell/python 运维脚本** → `06-infra-scripts/`
- **需求文档、API 文档、架构文档** → `07-docs-specs/`
- **旧版本、不用的备份** → `08-archive-legacy/`
- **看不出来用途的内容** → `99-inbox-unsorted/`

---

## 4. 冲突判定优先级（一个项目同时像多个类别）

当一个目录“既像网页又像云盘”时，用下面优先级：

1. **主业务功能优先**（该项目主要解决什么问题）
2. **运行入口优先**（主要启动命令对应哪一类）
3. **依赖关系优先**（被谁依赖更多）
4. 实在不确定，先放 `99-inbox-unsorted/`，待二次确认

---

## 5. 先确认再迁移：建议工作流

1. 先创建目录骨架（不移动任何文件）
2. 生成“迁移清单”并人工确认
3. 分批移动（每批只做一种类型）
4. 每批后做一次基本运行验证
5. 全部完成后再清理 `99-inbox-unsorted/`

推荐清单格式（`REORG_MAPPING.csv`）：

- `old_path,new_path,reason,status`
- `status` 使用：`pending / moved / verified`

---

## 6. 可直接执行：先建骨架

```bash
mkdir -p ftp/{01-web,02-cloud-drive,03-bot-automation,04-crypto-security,05-shared-components,06-infra-scripts,07-docs-specs,08-archive-legacy,99-inbox-unsorted}
mkdir -p ftp/{01-web,02-cloud-drive,03-bot-automation,04-crypto-security,05-shared-components}/{apps,libs,examples}
```

---

## 7. 请你确认这 3 件事（确认后我再给你第一批迁移表）

1. 以上 9 个顶层分类是否保留，是否要改名？
2. 你的“机器人”里是否包含爬虫/自动化任务？（决定是否用 `03-bot-automation`）
3. 加密相关是独立项目为主，还是更多是公共库？（决定主要落 `apps` 还是 `libs`）

你确认后，我可以直接按你的真实目录生成一份：

- **第一批建议迁移清单（old_path → new_path）**
- **冲突项清单（需要你拍板）**
- **低风险迁移顺序（当天可执行）**
