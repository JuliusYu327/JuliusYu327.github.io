---
title: "Active Directory 網域控制站移轉演練"
summary: "在實驗環境將 Windows Server 2016 的網域控制站角色移轉至 Windows Server 2025。"
weight: 50
showDate: false
showHero: false
showTableOfContents: false
---

**分類：系統實作**

## 情境

在實驗環境將 Windows Server 2016 的網域控制站角色移轉至 Windows Server 2025。

## 排查與處置

加入並升級新網域控制站，檢查複寫與 SYSVOL，移轉 FSMO 角色，再讓舊網域控制站退役。

![網域控制站移轉演練：加入 Windows Server 2025 DC、檢查複寫與 SYSVOL、移轉 FSMO，讓舊 DC 退役、驗證角色及共用目錄](/records/active-directory-migration-lab/workflow.svg)

圖：依本文整理的流程示意，非原始操作截圖。

## 結果

以 repadmin、dcdiag、FSMO 角色查詢及 NETLOGON／SYSVOL 共用確認結果；此為實驗環境驗證。
