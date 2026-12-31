---
title: "站點 IPsec VPN 斷線復原"
summary: "分點回報連線異常，防火牆有 IKEv2 協商紀錄，但隧道未建立。"
weight: 20
showDate: false
showHero: false
showTableOfContents: false
---

**分類：網路排障**

## 情境

分點回報連線異常，防火牆有 IKEv2 協商紀錄，但隧道未建立。

## 排查與處置

比對 IKE 日誌、對端設定與出口路由，確認連線嘗試使用的通道後，調整通道選擇。

![站點 VPN 斷線：IKEv2 有協商，隧道未建立、核對 IKE 日誌、對端與出口、調整通道選擇、跨點連線恢復](/records/site-vpn-ikev2-recovery/workflow.svg)

圖：依本文整理的流程示意，非原始操作截圖。

## 結果

調整後跨點連線恢復。這是設備上架後的維運事件，與初次割接的 Phase 2 參數問題分開記錄。
