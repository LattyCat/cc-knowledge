# cc-wiki — LLMが育てる個人ナレッジベース

> raw/ にソースを置くと、LLMが wiki/ を増築・整理し、時間と共に蓄積されていく個人知識ベースです。Claude Code のSkillとして定義されています。

## これは何？

- **RAGとは違う**: 質問のたびに検索するのではなく、**取り込み時** に wiki へ統合して蓄積する
- **LLMが書き、人間が指揮する**: ソースの選定・方針・質問は人間、要約・相互リンク・整合性チェックはLLM
- **Obsidian が閲覧UI**: `wiki/` 配下は通常のmarkdownなので、Obsidianでgraph viewや `[[リンク]]` を辿りながら確認できる

元ネタは Vannevar Bush の **Memex (1945)** — 個人が能動的に育てる、相互リンク型の知識空間という発想です。手作業では維持が破綻する規模の知識ネットワークを、LLMがメンテ役を引き受けることで現実的にする、というのがこのパターンの核心です。

## ディレクトリ構造

```
cc-knowledge/
├── raw/                 # 生ソース置き場（LLMは読むだけ、絶対に書き換えない）
│   └── assets/          #   画像などの添付
├── wiki/                # LLMが保守するwikiページ
│   ├── sources/         #   ソース単位の要約
│   ├── entities/        #   人名・組織・場所・モノ
│   ├── concepts/        #   概念・手法・トピック
│   └── syntheses/       #   複数ソースを横断したまとめ・比較・分析
├── index.md             # wiki全体の目次（検索代わりに使う）
├── log.md               # いつ何を取り込んだ／答えた／lintしたか
├── CLAUDE.md            # このインスタンス固有の規約（Claude Codeが自動読込）
├── README.md            # この文書
└── .claude/skills/llm-wiki/
    └── SKILL.md         # Skill本体（発火条件・手順が定義されている）
```

## セットアップ

1. このディレクトリで Claude Code を起動する
   ```bash
   cd ~/cc-knowledge && claude
   ```
2. Obsidian でも同じディレクトリを Vault として開く（推奨）
3. それだけで Skill が有効になります。`CLAUDE.md` と `.claude/skills/llm-wiki/SKILL.md` を Claude Code が自動で読み込みます

> **Tip**: ObsidianのWeb Clipper拡張で記事を `raw/` にクリップしたり、PDFをドラッグ&ドロップすると、そのまま取り込みの入力になります。

## 基本ワークフロー

### 1. Ingest — ソースを取り込む

`raw/` にファイルを置くか、URLを用意してから、Claude Code にこう伝えます:

> 「raw/ に置いたPDFを取り込んで」
> 「この記事を wiki に追加して: https://example.com/article」
> 「raw/notes/2026-04-15-meeting.md を wiki に入れて」

LLMは次を実行します:

1. ソースを読み、要点をあなたと議論
2. `wiki/sources/{日付}-{slug}.md` に要約ページを作成
3. 関連する entities / concepts / syntheses ページを一通り更新（一度に 5〜15 ページに及ぶことも）
4. 新しい概念があれば stub ページを作成
5. `index.md` と `log.md` を更新
6. 取り込み結果・矛盾・新しい論点を報告

> **品質のコツ**: 複数ソースを一度に投げるより、1つずつ取り込んで確認した方が品質が上がります。LLMと議論しながら進めてください。

### 2. Query — wikiに質問する

> 「wikiから答えて: 〜について分かっていることを整理して」
> 「A と B の違いを wiki からまとめて」
> 「これまでの取り込みの中で、X に関する矛盾はある？」

LLMは `index.md` → 関連ページ → リンク先、の順に読んでから回答します。

**良い回答は wiki に還流されます**: LLMが「これは後からまた欲しくなる回答だ」と判断した場合、`wiki/syntheses/` に保存して `index.md` に追加します。次回以降はそのページも検索対象になります。

### 3. Lint — wikiの健康診断

> 「wikiをlintして」
> 「孤立ページや矛盾がないかチェックして」

LLMは以下を洗い出します:

- ページ間の矛盾（同じ事実で値が食い違う）
- 新しいソースで上書きされるべき古い主張
- 孤立ページ（どこからもリンクされていない）
- 頻出するのにページがない概念
- 壊れた `[[内部リンク]]`
- リンクすべきなのにテキストのままの言及
- 追加調査で埋められそうな欠落データ

結果はチェックリストで提示されるので、必要なものだけ「これ直して」と指示してください。**自動では適用されません** — 人間の triage を経由するのがルールです。

## Obsidian併用のコツ

- **Graph view** で wiki の形状を俯瞰 — 孤立ページとハブページが一目で分かります
- **Web Clipper** 拡張で記事を `raw/` 直下にクリップ → そのまま ingest 可能
- **Dataview** プラグインを入れると、frontmatter をクエリして動的な一覧が作れます（例: 「今月追加されたソース」「source_count 5以上のページ」）
- **画像のローカル保存**: Settings → Files and links で `Attachment folder path` を `raw/assets/` に設定 → Hotkeys で `Download attachments for current file` にショートカットを割り当て → 記事クリップ後に一発で画像をローカルへ落とせます

## メンテナンス

### index.md の読み方

カテゴリ別にページが並ぶ目次です。LLMが取り込みのたびに更新します。テキスト検索より先にここを見ると目的のページにたどり着きやすくなります。

### log.md の読み方

時系列の ingest / query / lint の履歴です。最近の動きは以下で確認できます:

```bash
grep "^## \[" log.md | tail -10
```

### Gitでの管理

このディレクトリはそのまま `git init` できます。ingest / query / lint の単位でコミットすると履歴が追いやすくなります。

```bash
cd ~/cc-wiki
git init
git add .
git commit -m "initial wiki instance"
```

## よくある質問

### Q. 取り込んだソースを消したい

A. `raw/` からファイルを削除し、Claude Codeに「`raw/{filename}` を削除したので wiki から反映を外して」と伝えてください。LLM が該当 source ページを削除し、他ページの参照・source_count を整理します。

### Q. wikiに間違いを見つけた

A. 該当ページを直接編集しても問題ありません。ただし将来の ingest が上書きするリスクがあるので、LLMに「`{page}` のこの主張は誤り、正しくは〜」と伝えて直してもらうのが安全です。該当ページに dated note として訂正の経緯を残してくれます。

### Q. 複数のトピックを並行して運用したい

A. このディレクトリをコピーして別インスタンスを作ってください。`cc-wiki-research/` と `cc-wiki-book-notes/` のように用途で分けるのが一般的です。各インスタンスが独立した `CLAUDE.md` を持ちます。

### Q. raw/ を LLM が書き換えないか心配

A. Skill 定義で `raw/` は読み取り専用として明示されています。完全な物理ロックが欲しければ `chmod -R a-w raw/` で書き込み禁止にできます。

### Q. wiki が大きくなりすぎて index.md だけでは追えなくなったら？

A. その段階で [`qmd`](https://github.com/tobi/qmd) のようなローカル検索エンジンを追加するのが定番ルートです。LLMにMCPサーバとして見せるか、CLI経由で叩かせると、インデックスベースの retrieval から検索ベースに切り替えられます。

## 参考

- **Memex (Vannevar Bush, 1945)** — 個人向け相互リンク型知識ストアの原型
- **Tolkien Gateway** のような fan wiki — 何年もかけて人間が育てた知識ネットワークの一例。同じことを個人の読書ノートとしてLLM保守で再現するイメージ
- **qmd** — ローカルmarkdown向けのハイブリッド検索エンジン（BM25 + ベクタ + LLM re-rank）

## Skillの詳細

発火条件・ingest/query/lint の詳細手順・ページ規約などは `.claude/skills/llm-wiki/SKILL.md` を参照してください。このインスタンス固有の設定は `CLAUDE.md` にあります。
