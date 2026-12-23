# agent-skills-reference

AI agent skills 的出處清單，以及兩個小範例。

> **English summary:** An index of where common AI agent skills come from, matched by file hash against their source repositories, plus small browser-use and Spring Boot examples. Links only; no third-party skills are copied here. MIT licensed.

- **[SKILLS.md](SKILLS.md)**：685 個 skills 的來源與授權。只有連結，不收錄內容。
- **[browser-use/](browser-use)**：用 [browser-use](https://github.com/browser-use/browser-use) 操作瀏覽器的 Python 範例，需要 `BROWSER_USE_API_KEY`。
- **[springboot-demo/](springboot-demo)**：用 token 保護 API 的 Spring Boot 範例。

## 使用別人的 skill 之前

Skill 會指示 agent 執行指令，等同程式碼。

1. **看完整份內容**，包括附帶的 script。特別留意下載後執行、索取密鑰、要求略過確認的地方。可以用 [agent-skill-scanner](https://github.com/jackychenlu/agent-skill-scanner) 先掃一次。
2. **確認授權**。沒寫授權不代表可以自由使用；有些明文禁止再散布。
3. 還沒看過的 skill，不要給能讀到密鑰或正式環境的 agent 用。

## 授權

[MIT](LICENSE)。例外是 `springboot-demo/` 裡 Gradle 產生的 `gradlew`、`gradlew.bat` 和 `gradle/wrapper/`，採 [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)。SKILLS.md 連到的內容屬於各自的作者。

出處有誤或漏掉，歡迎[開 issue](https://github.com/jackychenlu/agent-skills-reference/issues)。
