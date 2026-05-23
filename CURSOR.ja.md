# このリポジトリを Cursor で使う

このプロジェクトには **Cursor のプロジェクトルール** が含まれているため、ここで作業すると Karpathy に着想を得た行動ガイドラインが自動的に適用されます。

## このリポジトリ内で使う

1. フォルダを Cursor で開きます。
2. [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc) は `alwaysApply: true` 付きでコミットされているため、追加のインストール手順は不要です。
3. Cursor の **Settings → Rules**（またはプロジェクトルール UI）で `karpathy-guidelines` が表示されていることを確認できます。

## 他のプロジェクトでも同じガイドラインを使う

**Cursor（推奨）:** `.cursor/rules/karpathy-guidelines.mdc` をそのプロジェクトの `.cursor/rules/` ディレクトリにコピーしてください（必要ならフォルダを作成）。既存のルールとは必要に応じて調整・統合できます。

**他のツール:** ルートの指示ファイルだけをサポートする環境では、代わりに [`CLAUDE.ja.md`](CLAUDE.ja.md) をそのプロジェクトへコピーしてください（または既存の指示ファイルに内容を統合してください）。

## オプション: 個人用 Agent Skills

同じ内容を `~/.cursor/skills` 配下の再利用可能なスキルとして使いたい場合は、[`skills/karpathy-guidelines/SKILL.ja.md`](skills/karpathy-guidelines/SKILL.ja.md) を使えます。個人用 skills ディレクトリにコピーまたはシンボリックリンクしてください。配置は普段の運用に合わせれば大丈夫です。

## Claude Code と Cursor の違い

- **Claude Code:** プラグイン marketplace と [`README.ja.md`](README.ja.md) の手順でインストールします。このリポジトリのプラグインがスキルを公開します。プロジェクト単位では `CLAUDE.md` を使うこともできます。
- **Cursor:** 上記のとおり、コミット済みの `.cursor/rules/` ファイルを使います。Cursor はデフォルトでは `.claude-plugin/` や `CLAUDE.md` を読みません。

## コントリビューター向け

4 つの原則を変更する場合は、**[`CLAUDE.md`](CLAUDE.md)** と **[`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)** を同期してください。公開している skill / plugin の文面も合わせる必要があるなら、**[`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)** も更新してください。
