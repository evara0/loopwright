# Loopwright

**简体中文** · [English](README.en.md)

Loopwright 提供一份可复用的 `AGENTS.md` 模板和两个 Skill，涵盖开工、实现、验收、合入和 Git 工作树回收。

## 主流程

总图对应 [AGENTS.md 模板](templates/AGENTS.md)中的四个开发阶段。

```mermaid
flowchart LR
    accTitle: Loopwright 主流程
    start("开工") --> implement("实现") --> verify("验收") --> closeout("收尾")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    class start,implement,verify,closeout step
```

## 快速开始

1. 将 `templates/AGENTS.md` 复制到项目根目录。已有 `AGENTS.md` 时，合入需要的规则。
2. 安装 [开发收尾](skills/development-closeout/SKILL.md)和[工作树回收审计](skills/worktree-cleanup-audit/SKILL.md)两个 Skill 的完整目录。
3. 在目标项目的 `README.md` 中记录集成分支、验收命令和环境。启用 OpenSpec 时，也记录规范同步、归档和校验方式。

## 开工

```mermaid
flowchart TD
    accTitle: 开工流程
    classify{"请求类型？"}
    classify -->|修改| route["选择变更流程"]
    route --> git["核对 Git 基线"]
    git --> confirm("确认开工信息")
    classify -->|问答| answer("直接回答")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    class route,git step
    class classify decision
    class confirm,answer done
```

修改任务按项目规则选择 OpenSpec 或轻量流程。首次修改前报告当前检出、开发基线和任务目录。有远端时先拉取远端引用并比较分支状态，遇到分叉或冲突时确认处理方式。

## 实现

```mermaid
flowchart TD
    accTitle: 实现流程
    work["按约定实现"] --> changed{"范围、基线或<br/>工作目录变化？"}
    changed -->|无| ready("进入验收")
    changed -->|有| review["重新确认"]
    review --> work

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    class work,review step
    class changed decision
    class ready done
```

沿用已确认的任务范围和工作目录。需求范围变化时重新判断流程，基线或任务目录变化时重新确认。

## 验收

```mermaid
flowchart TD
    accTitle: 验收流程
    check["执行 Agent 验收"] --> passed{"通过？"}
    passed -->|是| record["记录验收结果"]
    passed -->|否| fix("修复或补查")
    record --> manual{"需要人工验收？"}
    manual -->|需要| guide["提供验收指引<br/>等待确认"]
    manual -->|无需| skip("记录不适用")

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    classDef pause fill:#FDEEEA,stroke:#AA5649,color:#5E2923,stroke-width:1.5px
    class check,record,guide step
    class passed,manual decision
    class skip done
    class fix pause
```

Agent 分别报告格式校验和功能验证，记录验收版本、环境、结果及未覆盖项。需要人工验收时，提供对应版本、启动方式和预期结果，由验收人给出结论。

## 收尾

```mermaid
flowchart TD
    accTitle: 收尾流程
    invoke["发起收尾"]
    prepare["核对验收版本<br/>按需归档规范"]
    integrate["提交、合入<br/>集成检查"]
    push["按需推送"]
    audit{"审计通过<br/>且已获授权？"}
    keep("暂停回收")
    remove["回收工作树<br/>按授权归档会话"]
    done("完成收尾")

    invoke --> prepare --> integrate --> push
    push -->|独立工作树| audit
    audit -->|是| remove --> done
    audit -->|否| keep
    push -->|主工作树| done

    classDef step fill:#EAF2FF,stroke:#446DA9,color:#142F53,stroke-width:1.5px
    classDef decision fill:#FFF2D8,stroke:#A66A18,color:#4C2D06,stroke-width:1.5px
    classDef done fill:#E3F4EB,stroke:#368365,color:#153D30,stroke-width:1.5px
    classDef pause fill:#FDEEEA,stroke:#AA5649,color:#5E2923,stroke-width:1.5px
    class invoke,prepare,integrate,push,remove step
    class audit decision
    class done done
    class keep pause
```

Agent 验收通过后，可输入 `$development-closeout 收尾当前任务`。如果项目要求合入前人工验收，先取得对应版本的通过结论。提交、合入、推送、回收和会话归档分别按授权执行。

工作树回收审计只读核对 Git 登记、本地改动、独有提交和目标分支的包含关系。审计受阻或缺少回收授权时，暂停并保留工作树。
