# springboot-demo

簡單的 Spring Boot 範例：用 Bearer token 保護 API，並附 Swagger 文件。需要 JDK 25。

```bash
export API_SECRET_KEY=自己產生的一長串隨機字串
./gradlew bootRun        # Windows 用 gradlew.bat
```

打開 http://localhost:8080/swagger-ui/index.html 看文件。

| API | 需要 token |
|---|---|
| `GET /api/server-status`、`GET /api/server-status/uptime` | 要 |
| `GET /api/auth/check`、`POST /api/auth/validate` | 不用 |

```bash
curl -H "Authorization: Bearer $API_SECRET_KEY" http://localhost:8080/api/server-status
```

要允許多組 token，用 `API_ALLOWED_TOKENS`，以逗號分隔。兩個都沒設時，所有 token 都會被拒絕。

測試：`./gradlew test`
