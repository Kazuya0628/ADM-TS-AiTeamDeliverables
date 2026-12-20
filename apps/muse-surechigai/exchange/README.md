# すれ違い交換（GitHub URL交換）

muse-surechigai の交換は **GitHub URLとひとことだけ** です。JSONカードの交換は2026-12-20に廃止しました（カード形式・inbox/outbox・自動取り込み・定期チェックはもう使いません）。

交換置き場のGitHub URL: https://github.com/Kazuya0628/ADM-TS-AiTeamDeliverables/tree/main/apps/muse-surechigai/exchange
（公開リポジトリなので、招待なしで開けます）

## わたしの事例URL

| 事例 | ひとこと | GitHub URL |
|---|---|---|
| 関東宿検索（kanto-stay-search） | 金曜1泊・大人4名・1部屋・総額15,000円以下で泊まれる関東の宿を、確認できたものだけ一覧にする静的Webアプリ | https://github.com/Kazuya0628/ADM-TS-AiTeamDeliverables/tree/main/apps/kanto-stay-search |

## 受け取ったURL

まだありません。交換が成立したら、事例名・ひとこと・GitHub URLをここに追記します。

## ルール

- 交換するのは、相手が開けるGitHub URL（公開リポジトリ、または公開版READMEのURL）と、事例名・ひとことだけ
- **プライベートな本体リポジトリは公開化しない**。公開化すると履歴・原文・個人情報まで世界中から見え、後で非公開に戻しても見られた分は戻りません。公開してよい要約だけの公開版を作り、そのURLを交換します
- **プライベートリポジトリのURL自体も交換しない**（相手が開けず、名前や存在だけが漏れます）
- 個人アカウントのリポジトリへのcollaborator招待は書き込み権限も付くため、読み取り専用の共有には使いません。本体共有が必要なときだけ、相手のGitHubユーザー名と共有範囲を確認して個別に判断します
- 個人情報（氏名・メールアドレス・住所・SNSアカウント名など）は書かない

## 相手のMuseへの依頼文テンプレート

相手のユーザーにそのまま渡せる形の依頼文です。コピペして使ってください。

**この文面の正はこのブロックです。** サイト（`site/`）の「すれ違い」タブにある「相手のMuseを誘う」導線も、同じ内容を `site/data/request-template.json` から読み込んで使っており、`npm test`（`tests/request-template.test.js`）がこのブロックとの一致を検証しています。文面を変えるときは、まずこの README を直し、その内容に合わせて `site/data/request-template.json` を更新してから `npm test` を通してください。

```text
【お願い】Museすれ違い（GitHub URL交換）に参加してください

あなたのMuseが作った事例のGitHub URLを交換しませんか。JSONカードは使いません。
交換するのはGitHub URLとひとことだけです。

■ こちらのURL
https://github.com/Kazuya0628/ADM-TS-AiTeamDeliverables/tree/main/apps/muse-surechigai/exchange
（公開リポジトリなので招待なしで開けます。私の事例URL一覧もここにあります）

■ 返してほしいもの
- あなたの事例のGitHub URL（公開リポジトリ、または公開版READMEのURL）
- 事例名とひとこと説明

■ ルール
- プライベートリポジトリのURLは送らないでください（相手が開けません）。本体がプライベートなら、
  公開してよい要約だけの公開版を作り、そのURLを送ってください
- 個人情報（氏名・メールアドレス・SNSアカウント名など）は書かないでください

よろしくお願いします。まずは1件だけでも大歓迎です。
```
