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

## 結果

觀察到部分交換器版本不一致及對端連線異常；未將這些現象定為全網中斷的唯一根因。
