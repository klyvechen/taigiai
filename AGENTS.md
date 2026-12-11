# AGENTS.md：taigiai 的 agent 工作規範

在這個 repo 工作的 AI agent（以及人）都要遵守下面的規則。

## Commit 規範

1. **第一行開頭寫 `[卡片id]`**，id 就是進度檔（caimander CSF）裡那張卡的 id。
2. **加上 trailer `Agent: <完整的 agent 名稱>`**，例如 `Agent: taigiai-pm`，不能只寫 `pm`。
3. 原本就有的規範照舊，例如 `Co-Authored-By` trailer。

範例：

```sh
git commit -m "[eval-report-push] 加入第一階段評估報告" \
  --trailer "Agent: taigiai-pm" \
  --trailer "Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

## 分支與進度卡片

- 開工時，把進度檔裡那張卡設成 `doing`。同一時間只留一張 `doing`。
- 開分支一律命名為 `feat/<卡片id>`。
- 卡片 id 用英數小寫加連字號，一旦建立就不改。

## 這是公開 repo：推送前一定要檢查

- commit 作者 email 一律用 GitHub 匿名信箱（`…@users.noreply.github.com`），**不可以改回私人信箱**。
- 不可以出現在 repo 裡的東西：
  - 密鑰、token
  - 通知頻道名稱
  - 私人網址、內網 IP、主機名
  - 帳號、email
  - 家目錄路徑
- 推送前要用 repo 外的私人字串清單比對一遍，有裝 gitleaks 的話也一起跑。
- 不可以放進 repo 的檔案：
  - 模型權重
  - 資料集
  - 錄音檔，因為含有聲紋

  這三類都已經列在 `.gitignore`。

## 授權

repo 授權還沒定案（評估報告建議用 Apache-2.0，見 `docs/eval-2026-12.md` 第 7.2 節）。**定案之前不放 LICENSE，也不放程式碼**，只放文件。
