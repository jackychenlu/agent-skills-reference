<div align="center">

<h1>agent-skills-reference 📚</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%E6%94%B6%E9%8C%84-684%20%E5%80%8B%20skill%20%E7%9A%84%E5%87%BA%E8%99%95-6f42c1?style=for-the-badge" alt="收錄: 684 個 skill 的出處">
  <img src="https://img.shields.io/badge/%E4%BE%86%E6%BA%90-17%20%E5%80%8B%20repo-1f6feb?style=for-the-badge" alt="來源: 17 個 repo">
  <img src="https://img.shields.io/badge/%E5%85%A7%E5%AE%B9-%E5%8F%AA%E6%94%BE%E9%80%A3%E7%B5%90-2c7a4b?style=for-the-badge" alt="內容: 只放連結">
  <img src="https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-MIT-30363d?style=for-the-badge" alt="授權: MIT">
</p>

常見 AI agent skill <b>是從哪裡來的</b>、用什麼授權，<br>
再加上兩個可以照著改的小範例。

</div>

```mermaid
pie showData
    title 684 個 skill 來自哪裡
    "davila7/claude-code-templates" : 428
    "Orchestra-Research/AI-Research-SKILLs" : 80
    "openclaw/openclaw" : 42
    "softaworks/agent-toolkit" : 39
    "affaan-m/ECC" : 34
    "openai/skills" : 15
    "anthropics/skills" : 10
    "alirezarezvani/claude-skills" : 10
    "其他 9 個 repo" : 26
```

> **English summary:** An index of where common AI agent skills come from, matched by file hash against their source repositories, plus small browser-use and Spring Boot examples. Links only; no third-party skills are copied here. MIT licensed.

## 這裡有什麼 🎯

- [x] **[SKILLS.md](SKILLS.md)**：684 個 skills 的來源與授權。只有連結，不收錄內容
- [x] **[browser-use/](browser-use)**：用 [browser-use](https://github.com/browser-use/browser-use) 讓 AI 操作瀏覽器的 Python 範例
- [x] **[springboot-demo/](springboot-demo)**：用 token 保護 API 的 Spring Boot 範例，附 Swagger 文件

## 出處是怎麼查的 🔍

```mermaid
flowchart LR
    A["一個 skill 的<br>SKILL.md"] --> B["算出檔案的雜湊值"]
    B --> C{"和來源 repo<br>裡的檔案一樣嗎？"}
    C -->|"一模一樣"| D["內容相同<br>472 個"]
    C -->|"只有名稱一樣"| E["同名<br>212 個"]
    D --> F["SKILLS.md<br>連結和授權"]
    E --> F
```

比對日期是 2026-12-23。「同名」可能是版本更新，也可能是另一份。有些來源本身也是彙集，更早的作者請看該 skill 內的說明。

## 使用別人的 skill 之前 ⚠️

Skill 會指示 agent 執行指令，等同程式碼。

1. **看完整份內容**，包括附帶的 script。特別留意下載後執行、索取密鑰、要求略過確認的地方。可以用 [agent-skill-scanner](https://github.com/jackychenlu/agent-skill-scanner) 先掃一次。
2. **確認授權**。沒寫授權不代表可以自由使用；有些明文禁止再散布。
3. 還沒看過的 skill，不要給能讀到密鑰或正式環境的 agent 用。

## 環境需求 📦

看出處不用裝任何東西。要跑範例的話：

| 範例 | 需要 |
| :-- | :-- |
| `browser-use/` | Python、`browser-use` 和 `python-dotenv` 套件，以及 `BROWSER_USE_API_KEY` |
| `springboot-demo/` | JDK 25。Gradle 會自己下載 |

## 範例一：browser-use 🌐

`run_browser.py` 會打開瀏覽器，用 Google 搜尋「熱門新聞」，再回傳前 5 個標題。

```bash
git clone https://github.com/jackychenlu/agent-skills-reference.git
cd agent-skills-reference/browser-use
pip install browser-use python-dotenv
echo "BROWSER_USE_API_KEY=你的_key" > .env    # 不要 commit
python run_browser.py
```

## 範例二：springboot-demo 🔐

先回到 clone 下來的 `agent-skills-reference/` 資料夾，再執行：

```bash
cd springboot-demo
export API_SECRET_KEY=自己產生的一長串隨機字串
./gradlew bootRun        # Windows 用 gradlew.bat
```

打開 http://localhost:8080/swagger-ui/index.html 看文件，或直接呼叫：

```bash
curl -H "Authorization: Bearer $API_SECRET_KEY" http://localhost:8080/api/server-status
```

```mermaid
sequenceDiagram
    participant C as 你的程式
    participant F as TokenAuthenticationFilter
    participant A as ServerStatusController
    C->>F: GET /api/server-status<br>Authorization: Bearer …
    F->>F: 和 API_SECRET_KEY、<br>API_ALLOWED_TOKENS 比對
    alt token 正確
        F->>A: 放行
        A-->>C: 200，狀態、版本、記憶體
    else token 不對或沒帶
        F-->>C: 拒絕
    end
```

API 清單和多組 token 的設定在 [springboot-demo/README.md](springboot-demo/README.md)。

## 常見問題 🤔

### ❓ 為什麼不直接放 skill 的內容？

很多 skill 不允許再散布，例如 Anthropic 的 `docx`、`pdf`、`pptx`、`xlsx`。要用請到來源下載，並遵守它的授權。

### ❓ 我要的 skill 是「看各 skill」授權，可以用嗎？

這表示 GitHub 沒有認出整個 repo 的授權，請打開那個 skill 自己的授權檔。沒寫授權不代表可以自由使用。

### ❓ springboot-demo 每個 token 都被拒絕

`API_SECRET_KEY` 和 `API_ALLOWED_TOKENS` 都沒設時，所有 token 都會被拒絕。

### ❓ 出處有誤或漏掉

歡迎[開 issue](https://github.com/jackychenlu/agent-skills-reference/issues)。

## 授權 📝

[MIT](LICENSE)。例外是 `springboot-demo/` 裡 Gradle 產生的 `gradlew`、`gradlew.bat` 和 `gradle/wrapper/`，採 [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)。SKILLS.md 連到的內容屬於各自的作者。
