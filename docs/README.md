# ateliers-ai-skills のドキュメント

> 作成日: 2026-11-06
> 更新日: 2026-12-13
> 作成者: yuu503

> **運用終了（2026-12-13）:** 以下は旧運用の歴史資料です。[アーカイブの判断記録](archive-rationale.md) を参照してください。

`ateliers-ai-skills` は、Ateliers-Dev の共通作業で使う AI Skill を管理するリポジトリです。Skill の指示、日本語の説明、動作を確認するテストをまとめています。MIT ライセンスで公開しています。

## 読み始めるには

| 知りたいこと | ドキュメント |
| --- | --- |
| 今のアイデア・将来案を承認付きで Issue に保存 | [ateliers-github-issue](github-issue.md) |
| Skill の仕組みとファイル構成 | [Skill の基本](skills-basics.md) |
| 配置先、呼び出し方、更新方法 | [各 AI ツールでの使い方](ai-tools.md) |
| Skill レビューの用途と依頼例 | [ateliers-skill-review](skill-review.md) |
| 技術文書レビューの用途と依頼例 | [ateliers-document-review](document-review.md) |
| 管理者向け概要の作成と詳細への参照 | [ateliers-document-summary](document-summary.md) |
| Skill の一覧・検索・重複候補と JSON 出力 | [Skill Catalog](skill-catalog.md) |
| 新規 Skill の要件整理・作成・検証・PR | [ateliers-skill-create](skill-create.md) |
| PR 差分の技術所見・重大度・計画影響と証跡 | [ateliers-pr-review](pr-review.md) |
| PR/Issue の記録担当・投稿境界、レビュー前の品質プロファイルと Gate 例 | [レビュー記録と品質プロファイル](review-recording-and-quality-profiles.md) |
| 既存 Skill の改善判断・実装・回帰検証・PR | [ateliers-skill-improve](skill-improve.md) |
| Ateliers / Atelier Yu のブランド素材制作・承認・品質確認 | [ateliers-brand-design](brand-design.md) |
| 技術記事向け概念図・アーキテクチャ図の独立レビュー | [ateliers-design-review](design-review.md) |
| 作成・改善・レビューの組み合わせと引き継ぎ | [Skill 開発ワークフロー（Mermaid 図）](skill-development-workflow.md) |
| ChatGPT / Work などで行う操作、依頼例、承認・確認 | [Skill 開発・運用の操作手順](guides/skill-development-guide.md) |
| Windows の PowerShell でユーザー領域に Skill をインストール | [ローカル Skill インストール](guides/skill-installation.md) |

初めて利用する場合は、基本を読んだ後、利用する AI ツールの手順に進んでください。

## フォルダ構成

- このフォルダ直下には、Skill の説明や共通の利用情報を置きます。
- `guides/` には、インストールや開発・運用の具体的な手順を置きます。

文書の種類や配置を追加・変更した場合は、この README と該当するフォルダの README を更新してください。

リポジトリのファイル一覧やライセンス原文は [GitHub のリポジトリ](https://github.com/Ateliers-Dev/ateliers-ai-skills) で確認できます。
