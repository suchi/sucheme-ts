# エージェント向けのファイルの整え方(TypeScript)

フェイズ0の最初のセッションで、エージェント向けのファイルを、キットの雛形(`docs/upgrade/common/ai/`)に合わせて整えるときの、このリポジトリに固有の情報である。調べたコミットは `d5a11683807729349aa30a1b69ccf334c6f2609a`(2026-11-23)。行番号はこのコミットのもの。

## 1. いまのエージェント向けのファイル

エージェント向けのファイルは1つもない。

| ファイル | 有無 |
| --- | --- |
| `AGENTS.md` | ない |
| `CLAUDE.md` | ない |
| `.github/copilot-instructions.md` | ない |
| `.claude/`(`settings.json`、`hooks/`、`skills/`) | ない |
| `.agents/skills/` | ない |
| `.github/dependabot.yml` | ない |
| `.npmrc` | ない |

指示の代わりになっている文書と設定:

| ファイル | 行数 | 言語 | 中身 |
| --- | --- | --- | --- |
| `README.md` | 64 | 日本語 | 概要、主な機能、クイックスタートのコマンド、文書の一覧、技術の一覧 |
| `docs/ONBOARDING.md` | 323 | 日本語 | 前提(Node 20、npm 10)、コマンドの表(`:100-110`)、構成、開発の流れ、テストの書き方 |
| `docs/SOW.md` | 142 | 日本語 | 作業範囲とフェイズ(R5RS を目標とする古い計画) |
| `docs/adr/0001`〜`0004` | 41〜109 | 日本語 | 言語、ツール、R5RS の方針、ワークスペースの構成 |
| `biome.json` | 28 | - | リントと整形の規則(2空白、二重引用符、セミコロン、`noExplicitAny` と `noNonNullAssertion` は warn) |
| `.editorconfig` | 13 | - | LF、UTF-8、2空白、末尾の空白の削除(`*.md` を除く) |

コミットの履歴は、Conventional Commits の形(`feat:`、`fix:`)と、そうでないもの(`Add ...`、`Initial plan`)が混ざる。

## 2. 古い点、食い違う点、移す規則

### 食い違い(根拠つき)

| 場所 | 書いてあること | 実態 |
| --- | --- | --- |
| `README.md:35-36`、`docs/ONBOARDING.md:20`、`:43` | `npm install` のあと `npm run build` | `npm install` はロックファイルを書き換えうる(雛形はロックファイルどおりの導入を求める)。ルートの `npm run build` は、新しい checkout ではワークスペースを cli、core、web の名前の順に作るので、cli が core の型を見つけられず失敗する(終了コード 2。確かめた) |
| `README.md:30`、`:37`、`docs/ONBOARDING.md:29` | テストが「147件」 | いまは 147 件で合うが、測った値を散文に書かない規則に反する。消して表のコマンドを参照させる |
| `README.md:22`、`docs/SOW.md:9`、`:13`、`docs/R5RS-STATUS.md:315` | R5RS 完全準拠(または「ほぼ完全」) | 受け入れテストの測定は `current-state.md` の2章。`parameterize`、`call/cc` などに実装済みの印が付いているが働かない |
| `docs/ONBOARDING.md:8-11` | Node 20 LTS、npm 10 以上 | Node 20 は nodejs.org の一覧で EOL。待ち期間の設定には npm 11.10 以上が要る(5章) |
| `docs/adr/0003-r5rs-compliance.md:107` | `stdlib/init.scm` を Node では `readFileSync` で読む | 読まれていない。標準ライブラリは `packages/core/src/interpreter.ts:102` の埋め込みの文字列で、`init.scm` は 15 行の古い写し |
| `docs/adr/0004-monorepo-structure.md:62-77` | CI は lint、test、build の直列 | `ci.yml` では lint と test が並列で、build が両方を待つ |
| `.github/workflows/ci.yml:5` | push の対象に `copilot/**` | 雛形のブランチ名(`feature/`、`fix/`、`docs/`、`chore/`)と合わない。PR と push の両方で同じコミットの CI が2回走る |

### 残すべき規則と移し先(雛形の `AGENTS.md`)

| 規則 | 出どころ | 移し先 |
| --- | --- | --- |
| ESM の import のパスに `.js` の拡張子を付ける(`module: NodeNext`) | `docs/adr/0001-use-typescript.md:41`、`tsconfig.base.json:3-4` | 「開発フロー」の後に「実装の規則」の節を足して書く |
| core はブラウザでも動かす。core から Node の API(`process`、`node:fs`)を使わない。入出力はポートの抽象を通す | `docs/adr/0001-use-typescript.md:40`(移植性の要件)。いまは `packages/core/src/port.ts:50` などが破っている(`current-state.md` 5章) | 「プロジェクト概要」の表の下に1行と、「実装の規則」 |
| ワークスペースの間の依存は `"@sucheme-ts/core": "*"` で書く。ワークスペースの外に出したパッケージ(Web 版。`current-state.md` の 4.16)では `"*"` で書かない(公開のレジストリで同じ名前の別のパッケージを解決しうる) | `docs/adr/0004-monorepo-structure.md:98` | 「実装の規則」 |
| 整形と書式は Biome と `.editorconfig` に従う(手で整えない) | `biome.json`、`.editorconfig` | 検証コマンドの表のリントの行で足りる。散文には書かない |
| 型の付け替え(`as`)で判別共用体の網羅の検査を外さない | 規則としては新規(`current-state.md` 7.3) | 「実装の規則」 |

## 3. 雛形の `AGENTS.md` の `<...>` を埋める案

`<言語>` は TypeScript。会話と文書の言語は、いまの文書に合わせて日本語。

検証コマンドの表(「確かめた」は、調べたコミットを新しく clone し、npm 11.21.2 と Node 22.23.5 で実際に走らせたもの):

| 用途 | コマンド | 状態 |
| --- | --- | --- |
| セットアップ | `npm ci --ignore-scripts` | 確かめた。インストールスクリプトを持つ `@biomejs/biome`、`esbuild`、`fsevents` を走らせなくても、下のコマンドが通る |
| 単体テスト | `npm test --workspace packages/core` | 確かめた(Vitest、147 件、約1.3秒) |
| Scheme の振る舞いのテスト | なし | フェイズ0で作る(期待する出力つきの `.scm` を、ビルドした CLI で走らせるスクリプト)。作ったらこの行を埋める |
| 受け入れテスト | `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "node $PWD/packages/cli/dist/index.js" --json acceptance.json all` | 確かめた(ビルドの後。`all` で約30秒)。いまは import 宣言を受け付けないので、この前置きつきの形では全件が不合格で終了コード 1 になる。フェイズ1までは `--no-prelude` と `--baseline` を付けた後退の検査として走らせる |
| 受け入れテストの実行スクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/acceptance` | 言語に依存しない。キットの置き場所で走らせて通った(46 件、4 件は飛ばし) |
| 文書の検査のスクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/doccheck` | 言語に依存しない。キットを置いてから確かめる |
| 文書の検査、Web 版のビルドとテスト | フェイズ1で足す(雛形の表の行) | - |
| 規模を試すテスト | なし | フェイズ1で、深い再帰と末尾呼び出しの100万回を作る |
| リント・フォーマット | `npm run lint` | 確かめた(`biome check .`)。直すのは `npm run lint:fix` |
| 型チェック | `npx tsc --noEmit -p packages/core && npx tsc --noEmit -p packages/cli && npx tsc --noEmit -p packages/web` | 確かめた。cli と web は core の `dist/` の型を読むので、core のビルドの後に走らせる。いまある `npm run typecheck --workspace packages/core` は core だけ |
| ビルド | `npm run build --workspace packages/core && npm run build --workspace packages/cli && npm run build --workspace packages/web` | 確かめた(消した `dist/` から通る)。ルートの `npm run build` は新しい checkout で失敗するので、直すまで表に書かない |

注意:

- 受け入れテストは、各プログラムを新しい一時ディレクトリで走らせる。`--cmd "node packages/cli/dist/index.js"` のような相対パスは、実行スクリプトが、いまの作業ディレクトリから見た絶対パスに直す(`acceptance/README.md`)。表では、どこから走らせても同じになるよう `$PWD` を使い、リポジトリのルートで実行する。
- 受け入れテストの前に、core と cli をビルドする。`dist/` はコミットしない(`.gitignore`)。
- `ignore-scripts` を設定しても、`npm test` と `npm run <名前>` は、その名前のスクリプトを走らせる(`pre` と `post` のスクリプトは走らない)。npm 11.21.2 に付く文書の `ignore-scripts` の項に書いてある。
- 版を固定したら、表の上か「情報源」の節に、Node と npm の版を書く(`engines` と `.nvmrc` を正にし、文書はそれを指す)。

## 4. `.claude/settings.json` の `allow` に足す行

```json
"Bash(npm ci --ignore-scripts:*)",
"Bash(npm test --workspace packages/core:*)",
"Bash(npm run lint:*)",
"Bash(npm run build --workspace packages/core:*)",
"Bash(npm run build --workspace packages/cli:*)",
"Bash(npm run build --workspace packages/web:*)",
"Bash(npm run typecheck --workspace packages/core:*)",
"Bash(npx tsc --noEmit:*)",
"Bash(npx vitest run:*)",
"Bash(npx biome check:*)",
"Bash(node packages/cli/dist/index.js:*)",
"Bash(npm --version)",
"Bash(node --version)",
"Bash(npm ls:*)",
"Bash(npm audit:*)"
```

`ask` に足す行:

```json
"Bash(npm install:*)",
"Bash(npm i:*)",
"Bash(npm update:*)",
"Bash(npm uninstall:*)",
"Bash(npm audit fix:*)",
"Bash(npm publish:*)",
"Bash(npm pack:*)"
```

- `npm install` と `npm update` はロックファイルを書き換える(依存の判断は人間の確認が要る)。
- `npx` は、手元にないパッケージ名を渡すとレジストリから取って走らせる。`allow` には、ロックファイルにある道具(`tsc`、`vitest`、`biome`)の決まった形だけを書き、`Bash(npx:*)` のような広い行は書かない。

## 5. `.github/dependabot.yml` と npm の待ち期間

使っているエコシステム:

| `package-ecosystem` | `directory` | 根拠 |
| --- | --- | --- |
| `npm` | `/` | ルートの `package.json` と `package-lock.json`。ワークスペース(`packages/*`)はルートのロックファイル1つで管理している |
| `github-actions` | `/` | `.github/workflows/ci.yml`、`release.yml` |

雛形の `dependabot.yml` の `<package-ecosystem>` を `npm` にし、両方に `cooldown: default-days: 7` を付ける。

npm 自身の待ち期間の設定:

- 名前は `min-release-age`。値は日数(型は null または Number、既定は null)。設定すると、指定した日数より前に公開された版だけで依存の木を作り、該当する版がなければ誤りになる。`min-release-age-exclude` に書いた名前は対象から外れる。同じ設定の源に `before` もあれば `before` が勝つ。この説明は npm 11.21.2 に付く文書(`docs/content/using-npm/config.md` の `min-release-age` の項)で確かめた。docs.npmjs.com は、この調査の環境から開けなかった。
- 導入された版: npm 11.10.0(npm/cli の v11.10.0 のリリースノートの Features に「add min-release-age」)。
- リポジトリのルートに `.npmrc` を置く:

```ini
min-release-age=7
ignore-scripts=true
```

- この `.npmrc` で `npm ci` が通ることを、npm 11.21.2 で確かめた(`npm config get min-release-age` は `7`)。
- npm 10.9.9(Node 22.23.5 に付く版)は、この設定で警告を出さずに `npm ci` を終える。待ち期間は効かない(npm の文書の「古い版のマネージャは黙って無視することがある」に当たる)。手元と CI の npm を 11.10 以上にし、CI では `npm --version` を確かめて、下回れば失敗させる手順を入れる。
- CI で npm を上げるために `npm install -g npm@...` を使うなら、`latest` でなく、公開から7日以上たった版を明記する(待ち期間はそのコマンド自身にも要る)。どの Node の版にどの npm が付くかは、この調査では確かめていない。Node の版を決めるときに、その版の `npm --version` を確かめる。
- `.npmrc` は、サプライチェーンの設定を持つので、`dependabot.yml` と同じく、変更に人間の承認を要するファイルとして扱う(7章のフック)。

## 6. CI(`.github/workflows/`)

雛形の規則に照らした現状と直す点:

| ファイルと行 | 現状 | 直す点 |
| --- | --- | --- |
| `ci.yml:17`、`:35`、`:54` | `actions/checkout@v4` | コミットの SHA で固定し、版をコメントに残す。`with: persist-credentials: false` を付ける |
| `ci.yml:20`、`:38`、`:57` | `actions/setup-node@v4` | SHA で固定する |
| `ci.yml:75` | `actions/upload-artifact@v4` | SHA で固定する |
| `ci.yml:9-10` | `permissions: contents: read` | 最小である。保つ |
| `ci.yml:22`、`:40`、`:59` | `node-version: "20"` | EOL。版を決め、`node-version-file: .nvmrc` にする |
| `ci.yml:26`、`:44`、`:63` | `npm ci` | `--ignore-scripts` を付けるか、`.npmrc` に任せる。npm の版の確認の手順を前に置く |
| `ci.yml:3-7` | push(`main`、`copilot/**`、`feature/**`)と PR | push は `main` だけにし、PR で走らせる。`concurrency` と `cancel-in-progress` は `process.md` の注意に従って決める |
| `ci.yml:46-47` | 単体テストは core だけ | 受け入れテストのジョブを足す(下) |
| `release.yml:8-9` | ワークフロー全体に `permissions: contents: write` | 全体は `contents: read` にし、リリースを作るジョブにだけ `contents: write` を付ける |
| `release.yml:16`、`:19` | `actions/checkout@v4`、`actions/setup-node@v4` | SHA で固定する。checkout に `persist-credentials: false` |
| `release.yml:25` | `npm ci` | 上と同じ |
| `release.yml:56` | `softprops/action-gh-release@v2` | SHA で固定する。`process.md` は、タグの push で下書きのリリースを作り、人間が確かめてから公開すると決めているので、`draft: true` にする |
| `release.yml:30-31` | ルートの `npm run build` | 新しい checkout で失敗する順序(2章)。core、cli、web の順に作る形にする |

受け入れテストを CI に足すときの注意:

- 実行ファイルは、core と cli をビルドしてできる `packages/cli/dist/index.js`。ビルドのジョブの中で続けて走らせるか、`dist/` を成果物にして渡す。
- `--cmd` の中の相対パスは実行スクリプトが絶対パスに直すが、CI では作業ディレクトリに頼らないよう絶対パスで渡すのが確実である(`node "$GITHUB_WORKSPACE/packages/cli/dist/index.js"`)。
- `python3` が、使うランナーにあることを確かめる。導入のためのアクションを足すなら、SHA で固定する。
- 目標を満たすまでは、基準を満たさないことで赤にしない。結果の JSON(`--json acceptance.json`)を `actions/upload-artifact` で残し、実行スクリプトの `--baseline` で基準値からの後退を判定する。手順と基準値のファイルは `../common/process.md` の「5. 受け入れテストと CI」 に従う。
- フェイズ1で import 宣言を受け付けるまでは、前置きつきの結果は 0 件なので、`--no-prelude` の結果も並べて記録する。
- 受け入れテストは常駐メモリの上限(2 GiB)をプロセスグループに掛ける。循環するデータの印字(`write-cyclic`)は、いまは上限まで使ってから止められるので、ランナーのメモリに余裕を見る。

## 7. フックとスキル

フック:

- `block-dangerous-git.sh` と `protect-config.sh` は POSIX の `sh` と `jq` だけで書かれていて、言語に依存しない。そのまま `.claude/hooks/` に置き、実行権限を付ける。
- `block-copilot-review.sh` も、言語に依存しないので、そのまま使う。GitHub の Copilot へのコードレビューの依頼を止める(`../common/process.md` の「外部のレビュー」)。`settings.json` の雛形どおりに登録する。
- 足す点: `protect-config.sh` の確認の対象(`case "$subject" in` の並び)に、`.npmrc` と `package-lock.json` を足すことを提案する。`.npmrc` は待ち期間とインストールスクリプトの停止を持ち、`package-lock.json` は依存の版の固定そのものである。フックの変更は人間の承認を得てから行う。
- `.npmrc` には、手元で認証のトークン(`_authToken`)を書くことがある。リポジトリの `.npmrc` にはトークンを書かない規則を `AGENTS.md` のセキュリティの節に足し、利用者の `~/.npmrc` を読み取りの拒否(`Read(~/.npmrc)`)に足す。

スキル:

- 雛形のスキル(`slice`、`acceptance`、`adversarial-review`、`release`、`session-handoff`、`adr`、`grill-me`)は、そのまま `.agents/skills/` に置ける。
- `acceptance` の `<実行ファイル>` は `node $PWD/packages/cli/dist/index.js`。手順の最初に「core と cli をビルドする(`AGENTS.md` のビルドの行)」を足す。
- `slice` のミューテーションは、道具を入れずに手で書き換える形で足りる。ミューテーションの道具を足すなら、依存の追加として ADR に書く。
- `release`: 版の値が `packages/*/package.json` の3つと `packages/cli/src/index.ts:25` にある。版を1か所にするまでは、準備の PR で全部を更新する手順を書き足す。成果物は `release.yml` の `npm pack` の2つと web の zip。
