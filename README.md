# agent-skills-reference

個人蒐集的 AI agent skills 參考庫（`.agents/skills/`），另附 `browser-use/` 與 `springboot-demo/` 小範例。**這不是原創作品集**：skills 內容多為第三方彙集，僅供個人學習與參考。

> English summary: A personal reference collection of third-party AI agent skills plus small browser-use / Spring Boot examples. Not an original work collection — see licensing and safety notes below before reusing anything.

## ⚠️ 授權與出處
- `.agents/skills/` 內第三方內容**保留各自原授權與出處**，不適用本 repo 的 MIT；逐項出處盤點尚未完成（見 [NOTICE.md](NOTICE.md)），再散布前請先確認原授權。
- 僅 repo 根目錄文件（README/SECURITY/CONTRIBUTING/NOTICE）與自有範例程式碼以 MIT 釋出，見 [LICENSE](LICENSE)。

## ⚠️ 安全：skills 是供應鏈
Skill 檔案會指示 agent 執行指令，等同程式碼。安裝/啟用任何 skill 前：
1. 逐檔讀過 SKILL.md 與附帶 script，特別留意下載執行、shell 指令、要求密鑰、繞過確認的內容（prompt injection）。
2. 不要把未審查的 skill 指向含密鑰或正式環境的 agent。
3. 範例程式（browser-use/springboot-demo）相依版本可能偏舊，執行前先更新並在隔離環境試跑。

## 結構
- `.agents/skills/` — 第三方 skills 彙集（數量多，未逐檔審查）
- `browser-use/`、`springboot-demo/` — 小範例
- `.cursorrules` — 提醒先查 skills；使用前請自行審查內容

維護狀態：個人參考庫，不保證更新或可用性。
