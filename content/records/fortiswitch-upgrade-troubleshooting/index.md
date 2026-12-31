---
title: "FortiSwitch 升級後反覆離線"
summary: "防火牆與受管交換器升級後，部分交換器連線反覆中斷。"
weight: 40
showDate: false
showHero: false
showTableOfContents: false
---

**分類：設備維運**

## 情境

防火牆與受管交換器升級後，部分交換器連線反覆中斷。

## 排查與處置

比對防火牆 HA 同步、交換器韌體版本、FortiLink 管理狀態與 MCLAG 對端連線，將管理面離線與實際轉送分開檢查。

![受管交換器反覆離線：比較 HA 同步與韌體版本、檢查 FortiLink 與 MCLAG、分開驗證管理面與資料轉送、觀察到對端異常；根因未定](/records/fortiswitch-upgrade-troubleshooting/workflow.svg)

圖：依本文整理的流程示意，非原始操作截圖。

## 結果

觀察到部分交換器版本不一致及對端連線異常；未將這些現象定為全網中斷的唯一根因。
