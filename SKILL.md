# SKILL 大师 (Skill Master)

> 技能迭代与推荐系统

## 功能

### 核心能力

- **每日推荐**：每天从 ClawHub 获取 5 条精选 Skills
- **未配置汇报**：汇报未启动的 Skills（每天 5 条）
- **质量改进**：与 Multi-Agent Review 联动，评估和改进 Skills

### 错误处理

- **重试机制**：3 次指数退避重试（10s → 30s → 60s）
- **失败日志**：记录到 `~/.openclaw/logs/skill-master-audit.log`
- **快照备份**：每次推送备份到 `~/.openclaw/snapshots/skill-master/`

## 使用方法

### 触发方式

```bash
# 手动触发（按需调用）
python3 ~/.openclaw/workspace/scripts/skill_master.py --daily

# 查看帮助
python3 ~/.openclaw/workspace/scripts/skill_master.py --help
```

### Cron 自动执行

```bash
# 每天 09:00 自动推送
0 9 * * * cd ~/.openclaw/workspace && python3 scripts/skill_master.py --daily --notify feishu
```

## 配置

```json
{
  "daily_recommendations": 5,
  "unconfigured_report": 5,
  "clawhub_source": "https://clawhub.com/skills",
  "retry": {
    "max_attempts": 3,
    "backoff": [10, 30, 60]
  },
  "snapshot_path": "~/.openclaw/snapshots/skill-master/",
  "audit_log": "~/.openclaw/logs/skill-master-audit.log"
}
```

## 输出格式

```markdown
# SKILL 大师日报 - YYYY-MM-DD

## 🔥 推荐技能

| # | 技能名 | 描述 | 安装命令 |
|---|--------|------|----------|
| 1 | xxx | xxx | npx skills add xxx |

## 📊 未配置技能

| 技能名 | 原因 | 建议 |
|--------|------|------|
| xxx | 未安装 | npx skills add xxx

## 🎯 改进建议

- 建议1（来自 Multi-Agent Review）
- 建议2
```

## 与 Multi-Agent Review 联动

```
SKILL 大师发现问题 → Multi-Agent Review 评估 → 用户批准 → 执行改进
```

## 审计日志格式

```json
{
  "timestamp": "2026-02-15T09:00:00Z",
  "action": "daily_push",
  "result": "success",
  "recommendations_count": 5,
  "retry_attempts": 0,
  "error": null
}
```

## 文件结构

```
~/.openclaw/
├── scripts/
│   └── skill_master.py          # 主脚本
├── logs/
│   └── skill-master-audit.log   # 审计日志
├── snapshots/
│   └── skill-master/
│       └── YYYY-MM-DD/          # 每日快照
└── workspace/
    └── data/
        └── skill-master.json    # 推荐数据缓存
```

## 限制

- ClawHub API 访问可能受限
- 自动化修改需要用户批准
- 部分 Skills 可能不兼容

## 更新日志

### v1.1 (2026-02-15)
- ✅ 增强重试机制（3 次指数退退避）
- ✅ 添加审计日志
- ✅ 添加快照备份
- ✅ 标准化文档结构

### v1.0 (2026-02-15)
- 🎉 初始版本
- ✅ 技能推荐
- ✅ 未配置技能汇报
