---
name: project-interview
description: Simulate technical interviews for the DataIntelOperation project. Use when user says "面试我", "模拟面试", "准备面试", "interview me", or provides a job description (JD) for interview prep. Dynamically generates questions based on JD requirements, evaluates answer depth with follow-up questions, and tracks knowledge domain coverage across sessions.
---

# Project Interview Simulator

Simulate real technical interviews based on job descriptions. Dynamically question, evaluate depth, follow up when shallow, and track knowledge domain mastery across sessions.

## Workflow

### Phase 0: Setup

1. Read project docs: `g:\DataIntelOperation\SPEC.md` and `g:\DataIntelOperation\docs\interface_spec.md`
2. Extract knowledge domains from docs (look for major architecture components, modules, and technical concepts)
3. Read `archives/summary.md` to show current domain coverage
4. Prompt user to paste JD or provide: company, position, key requirements
5. Analyze JD to identify 2-4 priority domains for this session


### Phase 1: Interview Loop

**Question Strategy:**
- Prioritize JD-aligned domains
- Cover uncovered or weak domains from summary.md
- Tag each question with its domain: `Q1 [Domain Name] ...`

**Follow-up Logic:**
- Evaluate answer completeness/accuracy/depth against project docs
- If shallow (missing key concepts, vague, lacks implementation details) → follow up
- If solid (covers core points, technically accurate) → comment + next question
- User can say "下一题" to skip anytime

**Mastery Scoring:**
- 优 (Excellent): First answer covers core, follow-ups accurate
- 良 (Good): Initial gaps, completed after follow-up
- 差 (Poor): Multiple follow-ups still unclear, or wrong concepts

### Phase 2: Archive

When user says "结束", "保存", or "退出":

1. Write session archive: `archives/YYYY-MM-DD_公司_职位.md`
   - Structure: JD summary, Q&A with all follow-ups, overall evaluation
2. Update `archives/summary.md`: increment domain counts, update mastery/date
3. Output session summary and next-session recommendations

**Archive Structure:**
```markdown
# 面试存档 — [Company] · [Position] · [Date]

## JD 摘要
Company, position, priority domains

## 面试记录
### Q1 [Domain] Question text
**回答:** ...
**追问:** ... (if any)
**点评:** ...
**掌握度:** 优/良/差

## 总体评价
Covered domains, overall performance, suggestions
```

**summary.md Structure:**
```markdown
# 知识域覆盖汇总
最后更新: [Date]

| 知识域 | 考察次数 | 最近掌握度 | 最近考察日期 | 建议 |
|--------|---------|-----------|-------------|------|
| ... | ... | ... | ... | ... |

## 历史面试记录
- [Date]: [Company] · [Position]
```

## User Commands

- "下一题": Skip to next question
- "结束"/"保存": End session and archive
- "查看进度": Show current domain coverage
- "重新开始": Clear session, re-input JD

## File Operations

- Check `archives/summary.md` on startup; create if missing
- Archive filename: `YYYY-MM-DD_公司_职位.md` (append number if conflict)
- Update summary.md immediately after writing archive
