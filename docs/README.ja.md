# RetractionRisk Scanner for Zotero

[English](../#english) · [简体中文](../#简体中文) · [日本語](../#日本語) · [Español](../#español) · [Français](../#français) · [Deutsch](../#deutsch)

Zotero の文献一覧で、撤回状況、PubPeer コメント、X・Bluesky の否定的な投稿と色による注意表示を確認できます。

### インストール

このリポジトリの Releases から最新の .xpi をダウンロードします。Zotero で Tools → Plugins を開き、歯車から Install Add-on From File を選択してください。GitHub の Source code アーカイブはインストール用ではありません。

### 表示色

| 色 | 条件 |
| --- | --- |
| 濃赤 | 撤回または懸念表明。 |
| 赤 | PubPeer コメントと否定的なソーシャル投稿の両方、または調査者による言及。 |
| 黄 | PubPeer コメント、または X・Bluesky の否定的投稿が合計50件以上。 |
| 灰 | 条件未達。 |

赤は黄より優先されます。ホワイトリストとニュース・論説の除外規則は適用されます。不明データは別表示です。

批判は確認のための手掛かりであり、不正や撤回の必要性を証明するものではありません。

### 互換性

インストール対象は Zotero 7–10 です。

### データ

照会には DOI がウェブサイト、PubPeer、OpenAlex に送信されます。PDF、ノート、文献庫全体は送信されません。

### リポジトリ

文書とインストール用ファイルを提供します。
