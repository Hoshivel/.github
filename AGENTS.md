<!-- hoshivel:agent-rules v1 -> https://github.com/Hoshivel/workspace -->

# AGENTS.md — .github

> 共通流程以 [workspace](https://github.com/Hoshivel/workspace) 的 `AGENTS.md`
> 為準；本檔只列本倉庫規則。

## 0. 開工前

1. 讀 `../workspace/focus.md` 與 `../workspace/AGENTS.md`；缺少時先
   `git clone https://github.com/Hoshivel/workspace.git ../workspace`，
   取不到就停止並說明。
2. 待辦與日誌在 `workspace/todo/.github/`、`workspace/logs/.github/`；
   不得在本倉庫另建副本。

## 1. 入場閱讀順序

1. `README.md` 與 `profile/`：顯示於 `github.com/Hoshivel` 的四語組織簡介與深淺雙主題星圖橫幅。
2. `agents/`：本倉庫提供給 GitHub／VS Code 的可重用代理定義。
3. 要修改的 `agents/*.agent.md`：先讀 YAML frontmatter 的工具範圍、觸發方式與
   目標，再讀正文中的工作限制與編輯流程。

## 2. 驗證

改動後執行；通過後再更新該事項的工作區狀態：

- `python ../workspace/tools/check-agent-rules.py --root .. --verbose`：確認本倉庫與
  所有可見 sibling 倉庫都有入口，且沒有把共通工作狀態放回產品倉庫。
- `git diff --check` 與（暫存後）`git diff --cached --check`：確認所有修改與新增的
  Markdown、SVG 及 frontmatter 沒有空白錯誤。

## 3. 這個倉庫的特殊規則

- 本倉庫為公開倉庫：組織簡介與範例必須遵守 `workspace` `AGENTS.md` §1.10.1 公開邊界，
  不得暴露私有拓撲或內部倉庫細節；開源表僅精選面向外部使用者的公開專案（倉庫公開狀態判準
  依 `workspace` `AGENTS.md` §4.5 以 GitHub 即時 `visibility` 為準）。
- `profile/README.md` 與 `profile/README.{zh-CN,ja,en}.md` 四語同步維護：品牌名稱、
  標語、canonical 網域與術語（如「回合制策略／ターン制ストラテジー」「帳號／帳戶中心」
  「作品 `HV—01` 與服務不編號」及日英文不帶「星帆」）須與 `hoshivel-web` 品牌字典一致，
  試玩連結明確帶對應 `?lang=` 參數；`profile/README.md` 與 `profile/README.{zh-CN,ja,en}.md`
  內橫幅與多語切換一律使用相對於 `profile/` 的 `assets/banner-*.svg` 及 `README.md`／`README.{zh-CN,ja,en}.md`
  相對路徑，以同時支援組織首頁與分支預覽。
- 每個代理檔必須保留 YAML frontmatter 與 Markdown 正文；`tools` 只列出該代理實際
  允許使用的工具。
- 代理正文必須明確寫出目標範圍、不可使用的能力，以及完成前的重讀／驗證步驟；
  不得把 workspace 的跨倉庫流程複製進來。
- `agents/story-edit.agent.md` 的窄工具面是有意的安全邊界：故事編輯只能搜尋、讀取、
  編輯與提問，不得執行命令、測試、建置、瀏覽網路或呼叫子代理。
- 文件沿用各檔案現有語言與格式；工作狀態只記在 workspace。
