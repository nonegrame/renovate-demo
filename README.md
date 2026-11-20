# Renovate + GitHub Actions + Docker Hub

使用 **GitHub Actions 自架 Renovate**，定期檢查 Docker Hub 上 Base Image 的 Tag。當**同一個 Tag** 指向新的 SHA256 Digest 時，Renovate 自動建立 Pull Request；不自動升級版本 Tag。

> 本 branch（`dockerhub-version`）是改用 GCP Artifact Registry 之前的版本，只處理公開的 Docker Hub Image，**不需要任何 Registry 認證**。需要私人 Artifact Registry 請改用 `master` branch。

## 運作方式

```text
Docker Hub
  └─ python:3.14-slim-trixie ──> sha256:BBB   (可移動的 Tag)
           │
           ▼
GitHub Actions（每日 01:00 UTC 或手動觸發）
  └─ Renovate
       ├─ 解析 Dockerfile
       ├─ 查詢 Docker Hub 的 Tag / Digest
       └─ Digest 不同 → 建立 PR
```

```diff
-FROM python:3.14-slim-trixie@sha256:<OLD_DIGEST>
+FROM python:3.14-slim-trixie@sha256:<NEW_DIGEST>
```

Tag 不變，僅更新 Digest。若 Dockerfile 只寫 `:3.14-slim-trixie`，Renovate 會先建立 **Pin Digest PR**。

## 檔案

| 檔案 | 說明 |
|---|---|
| `Dockerfile` | 範例 Dockerfile，使用 `python:3.14-slim-trixie@sha256:...` |
| `renovate-config.js` | Renovate 自架設定 |
| `.github/workflows/renovate.yml` | 排程執行 Renovate 的 workflow |

## Renovate 設定重點（`renovate-config.js`）

- `enabledManagers: ["dockerfile"]`：只處理 Dockerfile。
- `pinDigests: true`：自動 Pin Digest 並追蹤變動。
- `automerge: false`：一律由人審核 PR。
- `onboarding: false`、`requireConfig: "ignored"`：不建立 onboarding PR，也不讀取 repo 內的設定檔。
- `packageRules`：對 `python` 停用 `major` / `minor` / `patch` / `replacement`，因此只會有 Digest 更新，不會升級版本或更換 Tag。

## 使用步驟

1. 修改 `renovate-config.js` 的 `repositories` 為你的 `<owner>/<repo>`。
2. 確認 Dockerfile 的 Base Image 與 `matchPackageNames`（預設 `python`）一致。
3. 在 GitHub 專案 **Settings → Actions → General** 將 Workflow permissions 設為 **Read and write**，並勾選 **Allow GitHub Actions to create and approve pull requests**。
4. 到 **Actions → Renovate → Run workflow** 手動觸發，或等待排程。
5. 有新 Digest 時，檢查並合併 Renovate 開出的 PR。

## 注意事項

- 使用內建的 `GITHUB_TOKEN`，**由它建立的 PR 不會觸發其他 workflow**（如 CI）；若需要，請改用 PAT 或 GitHub App Token。
- Docker Hub 匿名查詢有 rate limit；若頻繁觸發被限流，請設定 Docker Hub 帳號憑證（`hostRules`）。
- 若要升級版本 Tag（例如 3.14 → 3.15），需移除 `packageRules` 中對應的 `enabled: false` 設定。
