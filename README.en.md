<div align="center">

<h1>agent-skills-reference 📚</h1>

<p align="center">
  <img src="https://img.shields.io/badge/index-sources%20of%20684%20skills-6f42c1?style=for-the-badge" alt="index: sources of 684 skills">
  <img src="https://img.shields.io/badge/from-17%20repos-1f6feb?style=for-the-badge" alt="from: 17 repos">
  <img src="https://img.shields.io/badge/content-links%20only-2c7a4b?style=for-the-badge" alt="content: links only">
  <img src="https://img.shields.io/badge/license-MIT-30363d?style=for-the-badge" alt="license: MIT">
</p>

<h3>English | <a href="README.md">繁體中文</a></h3>

<b>Where common AI agent skills come from</b> and which licence they use,<br>
plus two small examples to build on.

</div>

```mermaid
pie showData
    title Where the 684 skills come from
    "davila7/claude-code-templates" : 428
    "Orchestra-Research/AI-Research-SKILLs" : 80
    "openclaw/openclaw" : 42
    "softaworks/agent-toolkit" : 39
    "affaan-m/ECC" : 34
    "openai/skills" : 15
    "anthropics/skills" : 10
    "alirezarezvani/claude-skills" : 10
    "9 other repos" : 26
```

## What's here 🎯

- [x] **[SKILLS.md](SKILLS.md)**: the source and licence of 684 skills. Links only, no copies
- [x] **[browser-use/](browser-use)**: a Python example that lets an AI operate a browser with [browser-use](https://github.com/browser-use/browser-use)
- [x] **[springboot-demo/](springboot-demo)**: a Spring Boot example that protects an API with a token, with Swagger docs

SKILLS.md is written in Traditional Chinese, but it is mostly names and links. Three terms are enough to read it: 內容相同 means identical, 同名 means same name only, and 看各 skill means the licence differs per skill.

## How the sources were found 🔍

```mermaid
flowchart LR
    A["A skill's<br>SKILL.md"] --> B["Hash the file"]
    B --> C{"Same as the file<br>in a source repo?"}
    C -->|"exactly the same"| D["Identical<br>472"]
    C -->|"only the name matches"| E["Same name<br>212"]
    D --> F["SKILLS.md<br>links and licences"]
    E --> F
```

They were compared on 2026-12-23. "Same name" may be another version of the skill, or a different one altogether. Some sources are collections themselves, so check the skill's own notes for the original author.

## Before you use someone else's skill ⚠️

A skill tells an agent which commands to run, so treat it like code.

1. **Read all of it**, including any scripts that come with it. Watch for anything that downloads and runs something, asks for keys, or says to skip confirmation. You can scan it first with [agent-skill-scanner](https://github.com/jackychenlu/agent-skill-scanner).
2. **Check the licence.** No stated licence doesn't mean you are free to use it, and some explicitly forbid redistribution.
3. Don't give a skill you haven't read to an agent that can reach keys or a production environment.

## Requirements 📦

You need nothing installed to look up sources. To run the examples:

| Example | Needs |
| :-- | :-- |
| `browser-use/` | Python, the `browser-use` and `python-dotenv` packages, and a `BROWSER_USE_API_KEY` |
| `springboot-demo/` | JDK 25. Gradle downloads itself |

## Example 1: browser-use 🌐

`run_browser.py` opens a browser, searches Google for 熱門新聞 ("top news"), and returns the first 5 headlines. The task it gives the AI is written in Chinese in the script, and you can change it there.

```bash
git clone https://github.com/jackychenlu/agent-skills-reference.git
cd agent-skills-reference/browser-use
pip install browser-use python-dotenv
echo "BROWSER_USE_API_KEY=your_key" > .env    # don't commit this
python run_browser.py
```

## Example 2: springboot-demo 🔐

Go back to the `agent-skills-reference/` folder you cloned, then run:

```bash
cd springboot-demo
export API_SECRET_KEY=a_long_random_string_you_generated
./gradlew bootRun        # on Windows, use gradlew.bat
```

Open http://localhost:8080/swagger-ui/index.html for the docs, or call it directly:

```bash
curl -H "Authorization: Bearer $API_SECRET_KEY" http://localhost:8080/api/server-status
```

```mermaid
sequenceDiagram
    participant C as Your program
    participant F as TokenAuthenticationFilter
    participant A as ServerStatusController
    C->>F: GET /api/server-status<br>Authorization: Bearer …
    F->>F: Compare with API_SECRET_KEY<br>and API_ALLOWED_TOKENS
    alt token is right
        F->>A: Let it through
        A-->>C: 200 with status, version, memory
    else token is wrong or missing
        F-->>C: Refused
    end
```

The list of APIs and how to allow several tokens are in [springboot-demo/README.md](springboot-demo/README.md) (Chinese).

## FAQ 🤔

### ❓ Why not include the skills themselves?

Many skills don't allow redistribution, such as Anthropic's `docx`, `pdf`, `pptx` and `xlsx`. To use one, download it from its source and follow its licence.

### ❓ The skill I want has the licence 看各 skill ("see each skill"). Can I use it?

That means GitHub couldn't recognise one licence for the whole repo. Open that skill's own licence file. No stated licence doesn't mean you are free to use it.

### ❓ springboot-demo refuses every token

When neither `API_SECRET_KEY` nor `API_ALLOWED_TOKENS` is set, every token is refused.

### ❓ A source is wrong or missing

Please [open an issue](https://github.com/jackychenlu/agent-skills-reference/issues).

## License 📝

[MIT](LICENSE). The exception is what Gradle generated in `springboot-demo/`: `gradlew`, `gradlew.bat` and `gradle/wrapper/`, which are under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). Everything SKILLS.md links to belongs to its own authors.
