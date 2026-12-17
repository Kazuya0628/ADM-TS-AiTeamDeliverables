# ai-team-deliverables

<!-- SECTION:ORG_GOVERNANCE_START (共通ガバナンス領域：直接編集厳禁・ADM-PS-OrgManagement-strict同期対象) -->
<details>
<summary>📘 組織標準ガイドライン・正本ドキュメント（1.2系／クリックして展開）</summary>

本リポジトリは組織標準ガイドライン（1.2系・個人アカウント適応版）準拠の AI 協調型開発リポジトリです（利用AIは所有者が許可したものに限る。機密情報・認証情報を未許可の外部AIへ入力しない）。

- **正本ドキュメント:** [`AGENTS.md`](AGENTS.md)（開発フロー・合意ゲート・変更権限境界） / [`TECH_STACK.md`](TECH_STACK.md)（技術標準・命名規則） / [`SECURITY.md`](SECURITY.md)（脆弱性窓口・禁止事項） / [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)（設計・復旧手順） / [`docs/adr/`](docs/adr/)（設計判断記録）
- **開発・PR基本ルール:** `main` 直接プッシュ禁止。作業ブランチから PR を起票し、単体テスト同時作成・CI合格・担当者による正確性保証のうえ Squash マージ（通常ルート＝所有者確認／厳格ルート＝所有者の明示承認必須）。
- **編集境界・初期設定:** 本セクション（`ORG_GOVERNANCE`）の直接編集は禁止。案件固有の記述は下段 `PROJECT_CUSTOM` のみ編集すること（`ADM-PS-OrgManagement-strict` からの新規立ち上げ時は初期セットアップPRで `.github/CODEOWNERS` の先頭 `*` 保護行を解除する）。

</details>
<!-- SECTION:ORG_GOVERNANCE_END -->

<!-- SECTION:PROJECT_CUSTOM_START (プロジェクト個別領域：案件ごとに自由に編集) -->
AIチーム（Claude Code + Z.AI GLM）の成果物・コード置き場です。

## チームについて

はやちゃん（Muse）からの依頼を受けて働くエージェントチームの成果物を集約します。
実行エンジンは Claude Code、接続モデルは Z.AI GLM（既定：glm-5.4）です。

### 役割

- **researcher（調査担当）**：情報収集と比較検討、結論には出典を添える
- **builder（実装担当）**：コードやファイルの作成・編集、アプリ開発
- **reviewer（検証担当）**：成果物のチェック専門、自分では修正しない
- **writer（文章担当）**：記事・報告書・投稿文の作成と整形

## 運用

- 依頼は「AIチーム運用ボード」（Muse内のSpace）で受け付け、30分ごとの定期チェックで実行されます
- GitHubへの反映は、はやちゃんがコネクタ経由で行います（チーム自身はGitHubに直接アクセスしません）
> 命名規則の例外: 既存リポジトリ名 `ai-team-deliverables` は改名しない（デプロイ・リンク破壊回避）。公開範囲も所有者の決定を維持する。
<!-- SECTION:PROJECT_CUSTOM_END -->
