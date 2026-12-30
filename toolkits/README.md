# Game Development Toolkits｜遊戲開發技術庫

> AI Skills 提供代理人工作方法；Toolkits 是可被專案選用的函式庫、編輯器、執行環境與工具。兩者分開管理。本庫只保存選型紀錄及官方來源連結，不等同安裝或相容性保證。

- [工具登錄表（JSON）](registry.json)：唯一機器可讀選型清單。
- [AI Agent 交接紀錄](AGENT-HANDOFF.md)：現況、執行邊界、測試及後續管理。
- [技術庫管理指南](MANAGEMENT.md)：狀態、審查、變更與交接流程。
- [總庫規範](../AGENTS.md) · [Skills 登錄表](../registry.json) · [TRPG collection](../collections/trpg.md) · [變更紀錄](../CHANGELOG.md)

## 2026-12-30 初始收錄

| 技術 | 用途 | TRPG適用性（主觀選型） | 狀態 |
| --- | --- | --- | --- |
| [Effekseer](https://github.com/effekseer/Effekseer) | 粒子與特效編輯 | 5/5 | 優先研究 |
| [Recast Navigation JS](https://github.com/isaac-mason/recast-navigation-js) | NPC尋路與群眾移動 | 4/5 | 未來擴充 |
| [JoltPhysics.js](https://github.com/jrouwe/JoltPhysics.js) | 物理與碰撞 | 3/5 | 備用、不替換Rapier |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | Godot大型3D地形 | 1/5 | 不適用目前TRPG |
| [Voxel Tools](https://github.com/Zylann/godot_voxel) | Godot體素地形 | 1/5 | 不適用目前TRPG |
| [Three.js](https://github.com/mrdoob/three.js) | 網頁渲染 | 既定方向 | 未於本次確認安裝 |
| [Rapier 3D](https://github.com/dimforge/rapier) | 3D骰子物理 | 既定方向 | 未於本次確認安裝 |

先保留 MVP 的 Three.js + Rapier 3D 方向；Effekseer 與 Recast Navigation 只在對應階段出現需求時進行獨立測試。不要為了收錄新工具而改動既有實作。

發現來源：[emricbuilds 的 Reel](https://www.instagram.com/reel/DhiY31Mqxnt/)；其公開貼文點名5個專案，其餘5個未確認名稱。能力查閱以各 GitHub README 和官方文件為依據。所有新候選均未安裝、未執行、未通過相容性測試，尚無採用版本；完整授權與供應鏈審查須在實際導入前完成。
