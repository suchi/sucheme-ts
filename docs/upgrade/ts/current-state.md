# 出発点の現状(TypeScript)

この文書は、目標水準(`../common/goal.md`)に対して、この実装のいまの状態を書く。計画のセッションが、コードを開き直さずに、足りないところと使える部品を把握するためのものである。コードの引用は、リポジトリのルートからの相対パスと行番号で示す。

## 1. 調べた版と依存

| 項目 | 値 |
| --- | --- |
| コミット | `d5a11683807729349aa30a1b69ccf334c6f2609a`(2026-11-23、`main` の先頭。依存の更新の PR #7 のマージ) |
| 版 | `0.1.0`(`packages/*/package.json` と `packages/cli/src/index.ts:25` の定数に別々に書いてある)。タグとリリースはない |
| 言語 | TypeScript(ロックファイルでは 5.9.3。`tsconfig.base.json` は `target: ES2022`、`module: NodeNext`、`strict: true`) |
| 実行環境 | Node.js。CI は Node 20(`.github/workflows/ci.yml:22`)。`engines` も `.nvmrc` もない。Node 20 は nodejs.org のリリースの一覧で EOL になっている。調べた環境は Node 22.23.5 |
| パッケージマネージャ | npm のワークスペース(`package.json:3` の `packages/*`)。ロックファイルは `package-lock.json`(lockfileVersion 3、165 項目) |

パッケージの構成:

| パッケージ | 中身 | 行数 |
| --- | --- | --- |
| `packages/core`(`@sucheme-ts/core`) | リーダ、評価器、マクロ、組み込みの手続き、`Interpreter` クラス | `src/` 10 ファイル 4878 行、`tests/` 4 ファイル 1016 行 |
| `packages/cli`(`@sucheme-ts/cli`) | Node.js の CLI と REPL。`bin` は `sucheme-ts` | `src/index.ts` 394 行 |
| `packages/web`(`@sucheme-ts/web`) | Vite と React のブラウザ用の REPL | `src/` 3 ファイル |

直接の依存(版はロックファイルの値):

| 依存 | 版 | 種類 | 用途 |
| --- | --- | --- | --- |
| `typescript` | 5.9.3 | dev | コンパイル(`tsc`)と型検査 |
| `@biomejs/biome` | 1.9.4 | dev | リントと整形(`biome.json`) |
| `vitest` | 4.1.12 | dev(core) | 単体テスト |
| `@types/node` | 25.3.0 | dev(core) | Node の型 |
| `react`、`react-dom` | 18.3.1 | 実行時(web) | ブラウザの UI |
| `vite`、`@vitejs/plugin-react` | 6.4.6、4.7.0 | dev(web) | ブラウザ用のバンドル |
| `@types/react`、`@types/react-dom` | 18.3.28、18.3.7 | dev(web) | 型 |

- 処理系の本体(core と cli)は、実行時の外部依存を持たない。数値、文字列、入出力は、JavaScript の組み込みと Node の標準モジュール(`node:fs`、`node:readline`)だけで書かれている。
- ロックファイルの中で、インストールスクリプトを持つのは `@biomejs/biome`、`esbuild`、`fsevents` の3つである。`npm ci --ignore-scripts` で入れても、リント、単体テスト、ビルドが通ることを確かめた(6章)。
- `npm audit` は、開発の依存の `picomatch`(4.0.0〜4.0.3)に high の勧告を1件報告する(調べた時点)。

## 2. 出発点の測定(ベースライン)

キットの受け入れテストを、`--no-prelude`(import 宣言を前に足さない形)で測った。通常の形(前置きつき)では、この実装は `import` を知らないため、すべてのプログラムが `Unbound variable: import` で止まり、3つの基準とも合格は 0 件である(確かめた)。

| 基準 | 合格 | 全体 |
| --- | --- | --- |
| probes(判定のあるもの) | 52 | 94 |
| identifiers | 462 | 557 |
| r7rs(節) | 4 | 18 |
| r7rs(記録されたテスト) | 420 | 513(途中で止まった節の残りは数えられていない) |

測り方: `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "node <絶対パス>/packages/cli/dist/index.js" --no-prelude --json acceptance.json all`。`all` の実行は約30秒かかった。

### 2.1 失敗したプローブ(分類ごと)

| 分類 | 失敗 | 主な原因(出力の最初の誤り) |
| --- | --- | --- |
| continuation | `reentry`、`dynamic-wind-reentry` | 継続の再入ができない。外に漏れた内部の例外の名前 `continuation` が誤りとして出る |
| core | `equivalence`、`eval-r5rs`、`shadow-syntax-keyword` | `(eqv? 1.0 1)` が `#t`。`eval` がない。`if` という名前の仮引数が使えない |
| macro | `custom-ellipsis`、`ellipsis-escape`、`hygiene-introduced-binding`、`hygiene-swap`、`referential-transparency` | `syntax-rules` が衛生的でない。独自の省略記号と `(... ...)` がない |
| numeric | `bignum`、`bignum-division`、`complex`、`exactness-prefix`、`nan-inf`、`r7rs-integer-ops`、`rational`、`string-conversion` | 数がすべて倍精度で、多倍長も有理数もない。`3+4i` を読めない。`(/ 1 0.0)` が誤りになる |
| r7rs | `case-lambda`、`comments`、`cond-expand`、`define-values`、`delay-force`、`error-object`、`eval-environment`、`guard-raise`、`import`、`list-procedures`、`parameterize`、`raise-continuable`、`vector-procedures`、`write-cyclic` | 未実装の構文と手続き。`#;` を読めない。`parameterize` が値を変えない。`write-cyclic` は止まらずにメモリの上限(2 GiB)で止められた |
| robustness | `deep-recursion-10k`、`-100k`、`-1m`、`equal-long-list` | `Maximum call stack size exceeded`(ホストのスタックあふれ) |
| string | `bytevectors`、`case-folding`、`char-names`、`escapes`、`read-line` | バイトベクタ、`string-foldcase`、`read-string` がない。`#\alarm` と `\x41;` を読めない |
| tco | `apply` | `apply` 経由の末尾呼び出しでスタックがあふれる |

`ops` の観察(`kind: observe`)では、誤りはすべて `<絶対パス>: <説明>` の1行と終了コード 1 になる。位置(行と桁)は出ない。

### 2.2 欠けている識別子(ライブラリごと)

| ライブラリ | 欠け | 主なもの |
| --- | --- | --- |
| `(scheme base)` | 47 / 238 | バイトベクタの一式、`cond-expand`、`define-values`、`error-object?` とその仲間、`features`、`include`、`numerator`、`denominator`、`exact-integer-sqrt`、`list-set!`、`read-string`、`string->vector`、`vector->string`、`string-copy!`、`vector-copy!`、`read-error?`、`file-error?`。`parameterize` と `syntax-error` は使用例が誤った結果になる |
| `(scheme r5rs)` | 17 / 222 | `eval`、`load`、`numerator`、`denominator`、`rationalize`、複素数の6つ、環境の3つ、`open-input-file`、`open-output-file`、`with-output-to-file` |
| `(scheme char)` | 3 / 22 | `char-foldcase`、`digit-value`、`string-foldcase` |
| `(scheme complex)` | 6 / 6 | すべて |
| `(scheme file)` | 7 / 10 | `open-input-file`、`open-output-file`、`file-exists?`、`delete-file` など |
| `(scheme process-context)` | 4 / 5 | `command-line`、`emergency-exit`、`get-environment-variable(s)` |
| `(scheme time)` | 3 / 3 | すべて |
| `(scheme write)` | 2 / 4 | `write-shared`、`write-simple` |
| `(scheme eval)` | 2 / 2 | `eval`、`environment` |
| `(scheme lazy)` | 1 / 5 | `delay-force` |
| `(scheme case-lambda)`、`(scheme load)`、`(scheme repl)` | 各 1 / 1 | すべて |

識別子の検査は `procedure?` を見るだけなので、合格に数えられても働かないものがある。`call/cc` と `call-with-current-continuation` は手続きとしては存在するが、呼ぶと必ず `call/cc: use as special form` の誤りになる(`packages/core/src/primitives.ts:1339`)。`call-with-input-file` は存在するが、中で使う `open-input-file` がない。

### 2.3 準拠テスト(r7rs)の節ごとの状態

| 節 | 判定 | 合格 / 落ちた / 誤り | 通らない原因 |
| --- | --- | --- | --- |
| 4.1 | pass | 27 / 0 / 0 | |
| 4.2 | incomplete | 20 / 0 / 2 | `case` の `=>` がない。`exact-integer-sqrt` が未束縛で停止 |
| 4.3 | incomplete | 1 / 1 / 2 | 衛生性。`...` が変数として評価されて未束縛で停止 |
| 5 | fail | 9 / 0 / 6 | `define-values` がない |
| 6.1 | pass | 25 / 0 / 0 | |
| 6.2 | incomplete | 0 / 0 / 0 | `3+4i` が読み取りの誤り。ファイル全体を先に読むので、1件も走らない |
| 6.3 | pass | 18 / 0 / 0 | |
| 6.4 | fail | 62 / 0 / 3 | `list-set!`、`member` と `assoc` の第3引数 |
| 6.5 | pass | 17 / 0 / 0 | |
| 6.6 | fail | 66 / 2 / 11 | `digit-value`、`char-foldcase` がない。`char-alphabetic?` が ASCII だけ |
| 6.7 | fail | 111 / 3 / 16 | `string-foldcase` がない。大文字小文字の特殊な対応 |
| 6.8 | fail | 28 / 0 / 15 | `string->vector`、`vector->string`、`vector-copy!` |
| 6.9 | incomplete | 0 / 0 / 13 | `#u8(` を読めない |
| 6.10 | incomplete | 30 / 0 / 3 | 継続の再入で `continuation` が漏れて停止 |
| 6.11 | incomplete | 6 / 3 / 8 | `raise-continuable` が値を返せない。誤りのオブジェクトがない |
| 6.12 | fail | 0 / 0 / 4 | `eval` と `environment` がない |
| 6.13 | incomplete | 0 / 0 / 0 | `'|\"|` を読めず、字句解析が文字列の途中と誤る(`Unterminated string`)。1件も走らない |
| 6.14 | incomplete | 0 / 0 / 1 | `get-environment-variables` が未束縛で停止 |

### 2.4 ベンチマーク

`bench` を `--no-prelude`、5回の中央値で1回だけ測った(Node 22.23.5、この調査の環境)。7本とも正しい出力を出した。

| プログラム | 中央値(秒) |
| --- | --- |
| fib | 0.343 |
| list | 1.299 |
| loop | 1.124 |
| sieve | 0.986 |
| startup | 0.047 |
| string | 0.467 |
| tak | 0.136 |

フェイズ0で、CI と同じ条件で測り直して基準値にする。

## 3. 構造

```mermaid
flowchart LR
  src["ソースの文字列"] --> lex["Lexer<br/>lexer.ts"]
  lex --> parse["Parser<br/>parser.ts"]
  parse --> ev["evaluate (木を辿る評価器と<br/>トランポリン) evaluator.ts"]
  ev <--> mac["applyMacro<br/>macros.ts"]
  ev <--> prim["組み込みの手続き<br/>primitives.ts"]
  ev --> out["出力のコールバック<br/>interpreter.ts"]
  interp["Interpreter.evalString"] --> parse
  cli["cli/src/index.ts"] --> interp
  web["web/src/App.tsx"] --> interp
```

| ファイル | 役割 |
| --- | --- |
| `packages/core/src/types.ts` | 値の型 `SchemeVal`(判別共用体)、`display` と `write` の印字、`SchemeError` などの例外のクラス |
| `packages/core/src/lexer.ts` | 字句解析。トークンは行と桁を持つ |
| `packages/core/src/parser.ts` | 再帰下降のパーサ。数、文字列、文字の解析もここ |
| `packages/core/src/evaluator.ts` | 特殊形式の分岐、手続きの適用、`call/cc`、`guard`、`define-record-type` |
| `packages/core/src/macros.ts` | `syntax-rules` の照合とテンプレートの展開(衛生なし) |
| `packages/core/src/primitives.ts` | 173 個の組み込みの手続き(`def(...)` の数) |
| `packages/core/src/environment.ts` | `Map<string, SchemeVal>` を親へ辿る環境 |
| `packages/core/src/interpreter.ts` | `Interpreter` クラス。出力の手続きを差し替え、Scheme で書いた標準ライブラリ(文字列に埋め込み)を起動時に評価する |
| `packages/core/src/port.ts` | 文字列ポートとコンソールのポート |
| `packages/core/stdlib/init.scm` | 15 行の古い写し。読み込まれていない(`interpreter.ts:102` の埋め込みの文字列が正) |

処理の流れ: `Interpreter.evalString` が、ソース全体を字句解析してから全部の式を読み(`interpreter.ts:85-92`)、1式ずつ `evaluate` に渡す。マクロは評価の途中で、呼び出しの頭が展開器の値に束縛されていたときに展開する(展開と評価が分かれていない)。印字は `types.ts` の `display` と `write` の2つの関数である。

## 4. 目標水準の項目ごとの状態

### 4.1 評価器と末尾呼び出し

いまの評価器は、ホストの再帰で木を辿り、末尾の位置だけを「末尾呼び出しの印」を返すトランポリンで回す形である。

```ts
// packages/core/src/evaluator.ts:29-47
export function evaluate(expr: SchemeVal, env: Environment): SchemeVal {
  ...
  while (true) {
    const result = evalStep(currentExpr, currentEnv);
    if (... result.type === "tail-call") {
      currentExpr = result.expr;
      currentEnv = result.env;
    } else {
      return result;
    }
  }
}
```

- 末尾でない部分式(引数、`if` の条件、列の途中)は、`evaluate` を再帰で呼ぶ(`evaluator.ts:96`、`383`)。Scheme の1段の呼び出しが、JavaScript の数段のフレームを使う。
- 確かめた結果: `(define (f n) (if (= n 0) 0 (+ 1 (f (- n 1)))))` は、既定の Node で深さ約920でスタックがあふれる(`(f 920)` は通り、`(f 925)` で `Maximum call stack size exceeded`)。基準は100万段である。
- 末尾呼び出しは、`if`、`cond`、`case`、`and`、`or`、`when`、`unless`、`begin`、`let` の類、名前付き `let`、`call-with-values` の消費側で効く(`tco` のプローブ8本のうち7本が合格)。`apply` は中で `applyProc` を非末尾で呼ぶので効かない(`primitives.ts:1240-1248`)。`call/cc` の本体の呼び出しも `try` の中の非末尾(`evaluator.ts:1156-1163`)で、100万回の反復でスタックがあふれる(確かめた)。`eval` はない。
- 末尾呼び出しの印 `SchemeTailCall` が、利用者の値の型 `SchemeVal` の一員になっている(`types.ts:100-104`)。機械の内部の状態が値の集合に混ざっている。
- 歩数で区切る評価はない。評価は `evalString` が返るまで止まらない。ブラウザの UI では、止まらないプログラムがタブを固める(推測。ブラウザでは確かめていない)。
- 特殊形式は、頭のシンボルの名前で分岐する(`evaluator.ts:80-83` の `switch (name)`)。束縛を見ないので、`(define (f if) (if 1 2 3))` は `if: expected 2 or 3 arguments` になる(確かめた)。`else` を束縛しても `cond` の `else` として働く。

使える部品: 値の判別共用体、`Environment` の連鎖、特殊形式ごとの検査の文面。評価器そのものは、継続を明示的なデータにする機械(`architecture.md` 1章)に置き換えが要る。

### 4.2 継続と dynamic-wind

`call/cc` は JavaScript の例外による脱出だけである。

```ts
// packages/core/src/evaluator.ts:1145-1163
    fn: (args) => {
      ...
      throw new ContinuationError(id, val);
    },
  };

  try {
    return applyProc(proc, [continuation], env);
  } catch (e) {
    if (e instanceof ContinuationError && e.id === id) {
      return e.value;
    }
    throw e;
  }
```

- `call/cc` から戻ったあとに継続を起動すると、捕まえる `try` がもうないので、`ContinuationError` が最上位まで漏れ、`<file>: continuation` で終了コード 1 になる(確かめた)。基準は、何度でも再入できることである。
- `call/cc` と `dynamic-wind` は特殊形式として実装されている(`evaluator.ts:294-318`)。同じ名前の組み込みの手続きもあるが、`call/cc` の手続きは誤りを投げるだけ(`primitives.ts:1339-1351`)なので、`(map call/cc ...)` や `(apply call/cc ...)` が働かない。
- `dynamic-wind` は `try ... finally`(`evaluator.ts:310-317`)。脱出では `after` が呼ばれる(`dynamic-wind-escape` は合格)が、再入の `before` はない。
- `guard` は JavaScript のすべての例外を捕まえる(`evaluator.ts:793-801`)ので、`guard` の中から外の継続で脱出すると、`guard` が脱出を横取りする。`(call/cc (lambda (k) (guard (e (#t 'caught)) (k 'escaped))))` は `caught` になる(確かめた。正しくは `escaped`)。スタックあふれの `RangeError` も `guard` に捕まる。

### 4.3 例外

- 誤りは `SchemeError`(JavaScript の例外のクラス)で投げる(`types.ts:277-285`)。`raise` も `SchemeError` を投げ、値を `display` した文字列をメッセージにする(`primitives.ts:1630-1633`)。
- `guard` と `with-exception-handler` は、捕まえた例外の `message` を文字列にしてハンドラに渡す(`evaluator.ts:333-334`、`794-796`)。そのため、`(raise 'boom)` を `guard` で受けると、`e` はシンボルでなく文字列 `"boom"` になる(`guard-raise` のプローブで `(caught boom) str`)。`(raise (list 1 2))` も文字列になる。
- `with-exception-handler` は、例外がスタックを巻き戻したあとでハンドラを呼び、ハンドラの戻り値を `with-exception-handler` の値として返す。`raise-continuable` の地点に値を戻せない(ハンドラが `10` を返すとき、`(with-exception-handler h (lambda () (+ 1 (raise-continuable 5))))` が `11` でなく `10` になる。確かめた)。`raise` のハンドラが戻ったときの二次の誤りもない。
- 誤りのオブジェクトがない。`error` の irritants は `SchemeError` に持たせているが(`primitives.ts:1612`)、Scheme から取り出す手続き(`error-object-message` など)がない。`read-error?`、`file-error?` もない。
- 処理系が上げる誤り(`(car 5)`、未束縛の変数)は `guard` で捕まえられる(`guard-primitive-error` は合格)。この点は保てばよい。

### 4.4 値の表現

`SchemeVal` は `type` を判別子にした判別共用体で、15 種ある(`types.ts:3-18`)。印字は `switch` の最後で `never` に代入し、網羅を型で検査している(`types.ts:270-272`)。この書き方はそのまま生かせる。

足りないこと:

- 種類が閉じていない。`define-record-type` のレコードは、`primitive`(組み込みの手続き)に `__tag__` などの余分なプロパティを足したもので表す(`evaluator.ts:904-923`)。`(procedure? p)` が `#t` になり、`(p 'y)` でフィールドが読め、`write` は `#<primitive #<record point>>` と書く(確かめた)。プロミスも `primitive` で表す(`evaluator.ts:244-254`)。
- バイトベクタ、EOF オブジェクト(いまは `name: "#<eof>"` の `primitive`、`primitives.ts:31-35`)、条件オブジェクト、パラメータ、環境の種類がない。
- 値の種類に内部のもの(`tail-call`、`values`、`macro`、`undefined`)が混ざっている。
- シンボルは毎回新しいオブジェクトを作り(`types.ts:186-188`)、`eq?` は名前の文字列で比べる。正しくは動くが、`eq?` の度に文字列を比べる。
- リテラルの定数を変更できる。`(define (f) "abc")` の結果に `string-set!` すると、次の `(f)` が `"zbc"` を返す(確かめた)。`'(1 2)` への `set-car!` も通る。`string-set!` は JavaScript の文字列を作り直して `value` を書き換える(`primitives.ts:922-934`)。

### 4.5 数値塔

数はすべて JavaScript の `number`(IEEE 754 倍精度)で、正確かどうかは別の真偽値で持つだけである。

```ts
// packages/core/src/types.ts:35-39
export interface SchemeNumber {
  type: "number";
  value: number;
  exact: boolean;
}
```

`BigInt` はコードのどこにも使われていない。確かめた誤り:

| 入力 | 結果 | 基準 |
| --- | --- | --- |
| `(* 99999999999 99999999999)` | `9.9999999998e+21` | 正確な `9999999999800000000001` |
| `(expt 2 100)` | `1.2676506002282294e+30` | 正確な整数 |
| `(+ 9007199254740992 1)` | `9007199254740992` | `9007199254740993`(黙った誤り) |
| `(/ 1 3)` と `(exact? (/ 1 3))` | `0.3333333333333333` と `#t` | `1/3` |
| `#e0.1` | `0` | `1/10`(`parser.ts:194-199` が `Math.round`) |
| `(exact 2.5)` | `3` | `5/2`(`primitives.ts:538-541` が `Math.round`) |
| `(= 9007199254740993 9007199254740992.0)` | `#t` | `#f` |
| `(eqv? 1.0 1)`、`(eqv? 0.0 -0.0)` | `#t`、`#t` | `#f`、`#f`(`eqv?` が正確さを見ない、`primitives.ts:174-190`) |
| `(- 0.0)`、`100.0` の印字 | `0`、`100` | `-0.0`、`100.0` |
| `(/ 1.0 0)` | 誤り `/: division by zero` | `+inf.0` |
| `(string->number "1e500")` | `1` | `+inf.0`(`primitives.ts:558-574` が先に `parseInt`) |
| `(quotient 7 2.0)` | `3`(正確) | `3.0` |
| `3+4i` の読み取り | `Invalid number` でファイル全体が止まる | 読める(複素数を扱わないなら誤りにせず扱いを ADR に) |

- 読み取りは `Number(raw)` と `Number.parseInt` に頼る(`parser.ts:162-229`)。`inf`、`0x10`、`1_000` は、字句解析が数の文字を区切るので、たまたまシンボルか別のトークンになるが、R7RS 7.1.1 の文法による検査ではない。
- 印字は `Number.prototype.toString` をそのまま使う(`types.ts:216-220`)。往復できる最短の桁は得られるが、`1e+21` の形と、小数点の欠け(`100`)が基準に合わない。
- 使える部品: 三角関数などの不正確な初等関数(`Math` の上に薄くかぶせたもの)。

### 4.6 文字列と Unicode

文字列は JavaScript の `string`(UTF-16 の符号単位の列)を、文字は長さ1以上の `string` をそのまま持つ(`types.ts:41-54`)。

- `string-length` と `string-ref` は符号単位で数える(`primitives.ts:908-920`)。基本多言語面の外の文字 U+1F600 だけの文字列の `string-length` は `2`、`a`、U+1F600、`b` の文字列への `(string-ref s 1)` は片割れのサロゲートを返す(ソースに U+1F600 を直接書いて確かめた)。一方 `string->list` は `Array.from` でコードポイントに分ける(`primitives.ts:958`)ので、同じ文字列で `string-length` と `(length (string->list s))` が食い違う。
- `integer->char` と `#\x...` は `String.fromCharCode`(`primitives.ts:1052-1058`、`parser.ts:306`)で、16ビットに切り詰める。`(integer->char 128512)` は別の文字になる。サロゲートの範囲 `55296` を誤りにしない。
- `char-upcase` は `toUpperCase`(完全な写像)を使うので、`(char-upcase #\ß)` が2文字の「文字」`#\SS` になる(確かめた)。`char-alphabetic?` と `char-numeric?` は ASCII の正規表現(`primitives.ts:1059-1064`)。`char-foldcase`、`string-foldcase`、`digit-value` はない。
- 字句解析は符号単位で1つずつ進む(`lexer.ts:56-65`)。文字名は `alarm` がなく(`#\alarm` は `#\a` と読まれる。確かめた)、文字列の `\x41;` を読めない(`"a\x41;b"` が `"ax41;b"`)。`|...|` の識別子を読めない。
- 使える部品: `string-append`、`substring` などの、JavaScript の文字列の操作に薄くかぶせた手続き。表し方を決めたあとに書き直す。

### 4.7 マクロと衛生性

`syntax-rules` は、パターン変数を置き換えるだけの非衛生な展開である。テンプレートの中の束縛されていないシンボルは、そのまま出力される(`macros.ts:186-199`)。リテラルの照合は名前の一致だけ(`macros.ts:24-27`)。

- `swap!` の一時変数が利用者の変数を捕まえる、`if` を再束縛するとマクロの中の `if` も変わる(`hygiene-swap`、`referential-transparency` が不合格)。
- 独自の省略記号、`(... ...)` がない。省略記号の付いた変数を深さ0で使うと誤り(`macros.ts:190-194`)。
- `let-syntax` と `letrec-syntax`、内部の `define-syntax`、ベクタのパターン、末尾のパターンは、非衛生の範囲で働く(関連するプローブは合格)。
- 埋め込みの標準ライブラリ(`interpreter.ts:325-448`)が `let`、`cond`、`case`、`do`、`and`、`or`、`when`、`unless`、`parameterize` を `define-syntax` で定義しているが、評価器が同じ名前を特殊形式として先に分岐するので、これらの定義は使われない。`do` の定義(`interpreter.ts:390-398`)は誤ってもいる。展開器を作り直すときに消す。

### 4.8 ライブラリと import

`define-library`、`import`、`cond-expand`、`include`、`features` がない。大域の環境は処理系に1つ(`Interpreter.globalEnv`)で、組み込みの手続きと Scheme で書いた定義が同じ表に入る。利用者が `car` を再定義すると、Scheme で書いた標準の手続き(`cadr` など)の中の `car` も変わる(`(define (car x) 99)` の後で `(cadr (list 1 2))` が `99`。確かめた)。

### 4.9 ポートと入出力

- 現在のポートは、モジュールの大域の `let` 変数である(`primitives.ts:193-211`)。複数の `Interpreter` で共有され、パラメータでもない。
- `Interpreter` は `display`、`write`、`newline`、`write-char` を、ポートの引数を無視してコールバックに書く版で上書きする(`interpreter.ts:32-71`)。そのため、`(display "X" p)` を文字列ポートに書いても標準出力に出て、`get-output-string` は空になる。`(display "err" (current-error-port))` も標準出力に出る(どちらも確かめた)。`with-output-to-string` も中身を取れない。
- 現在の入力ポートは常に空の(EOF を返す)ポートで、標準入力につながっていない(`primitives.ts:193-199`)。`(read-line)` は標準入力にデータがあっても EOF を返す(確かめた)。
- `read` は、1文字読むたびに、それまでの全体を解析し直す(`primitives.ts:1568-1597`)。入力の長さの2乗の時間になる。
- ファイルのポート、バイナリのポート、`read-string`、`read-u8` などがない。
- 使える部品: `SchemePort` の形(`types.ts:81-89`)と文字列ポート(`port.ts`)。ただしポートは関数を持つ構造体で、方向とテキストかバイナリかの区別が足りない。

### 4.10 誤りの位置

字句解析のトークンは行と桁を持つ(`lexer.ts:21-26`)が、パーサが捨てる。実行時の誤りに位置はない。読み取りの誤りは `Unterminated list starting at line 4` のように行だけを文面に含める。

### 4.11 資源の上限と深い再帰

- 深い再帰は約920段でホストのスタックがあふれる(4.1)。あふれは `RangeError` として捕まり、`<file>: Maximum call stack size exceeded` と終了コード 1 になる。シグナルでは落ちないが、Scheme の誤りとしての報告でもなく、`guard` に捕まってしまう(4.2)。
- ホストの再帰が残っている処理: パーサ(`parser.ts:61` の `parseExpr` と `parseList` の相互再帰)、`equal?`(`primitives.ts:141-170`。`cdr` も再帰するので、長さ10万の素のリストでもあふれる。`equal-long-list` が不合格)、印字の `car` 方向(`types.ts:246`)、マクロの照合と展開、`quasiquote`、`unquote-splicing` の連結(`evaluator.ts:1053-1057`)。
- 歩数の上限も、ヒープの上限もない。
- ヒープの上限を足すとき、JavaScript には回収を起こす標準の手段が無い(`gc()` は Node の起動の引数で出す特別な関数で、ブラウザには無い)。そのため、`web-runtime.md` の「3. 評価の契約」のヒープの上限の要件を満たす数え方として、評価器が自分でオブジェクトの大きさを数え、根から辿って生きている分を数え直す形になる。数え直す時機は ADR で決める。値が JavaScript の局所変数にだけある場所では数え直さない。上のホストの再帰が残る処理の最中と、作りかけの値を局所変数だけに持つ組み込みの手続きの最中がそれにあたる(例: `arrayToList` は作りかけのリストを局所変数 `result` だけに持ち、`vector->list` がこれを使う。`types.ts:170-176`、`primitives.ts:1160-1168`)。数え直しを評価器の歩みの区切りと評価の開始(ソースを写す前。`web-runtime.md` の「3. 評価の契約」)に限るのが単純で、そのときは `web-runtime.md` の要件のとおり、歩みの区切りの間に評価器が確保した大きさの合計にも上限を置く。

### 4.12 循環するデータ

- `write` と `display` は循環を見ない。循環するリストの `write` は、文字列を伸ばし続けてメモリを使い果たす(`write-cyclic` が 2 GiB の上限で止められた)。
- `length` は循環するリストで止まらない(確かめた。`list?` だけは訪問済みの集合で止まる、`types.ts:133-142`)。`equal?` も止まらない。
- ごみの回収は JavaScript の GC(追跡型)に任せており、循環するごみも回収される(この点は基準を満たす見込み。長時間の試験はしていない)。

### 4.13 表示に依存しない入口(セッション)

`Interpreter` クラス(`interpreter.ts:13-99`)が、出力のコールバックを受け取る入口になっている。CLI と ブラウザの UI はどちらもこれを使う。セッションの土台として使える。

足りないこと: 評価の結果は例外か値で返り、誤りの位置がない。歩数で区切れない。継続行の判定は CLI が括弧を数えて行う(`packages/cli/src/index.ts:199-222`。文字のリテラル `#\(` で誤る)。束縛された名前の一覧の口はない(`Environment.getOwnBindings` はある、`environment.ts:52-54`)。標準ライブラリの読み込みの誤りは `console.error` に書いて握りつぶす(`interpreter.ts:77-82`)。

### 4.14 CLI の約束

| 約束(`cli-contract.md`) | いまの振る舞い(確かめた) |
| --- | --- |
| `sucheme <file> [args...]` | 位置引数はすべてファイルとして順に実行する(`index.ts:364-367`)。プログラムへの引数を渡せない。`command-line` はない |
| 捕まえられない誤りの書き方 | `<絶対パス>: <説明>`(`index.ts:157-171`)。`error: ` の前置きと行と桁がない |
| 読み取りの誤り | ファイル全体を先に読むので、誤りより前の式も実行されない。終了コード 1 |
| `exit` の引数 | 数だけを受け付ける(`primitives.ts:1662-1666`)。`(exit #f)` は誤り。`dynamic-wind` の `after` を呼ばない。`emergency-exit` はない |
| ファイルを開けない | `sucheme-ts: cannot open file '<name>': No such file`、終了コード 1(基準は `cannot read <file>: <理由>` と 66) |
| 標準出力に書けない | 扱いがない |
| 引数なし | REPL。あいさつを書き、プロンプトは `scheme> `。`readline` を `terminal: true` で作る(`index.ts:227-231`)ので、パイプの入力でも入力を写し返す |
| `--version`、`--help` | どちらも終了コード 0。`--version` は `sucheme-ts 0.1.0` |
| 知らないオプション | 終了コード 1(基準は 64) |
| 標準エラーの前に標準出力を書き出す | 標準エラーへの書き込みが標準出力に行ってしまう(4.9) |
| 出力が欠けない | 欠ける。下の5章 |

CLI には約束にないオプション(`-e`、`-l`、`-i`、`-q`、`-b`、`--no-write`)がある。残すかは、約束と矛盾しない範囲で計画で決める。

### 4.15 テスト

Vitest の単体テストが 4 ファイル 147 件(`packages/core/tests/`)。どれも `Interpreter` に文字列を評価させて印字の結果を比べる形で、Scheme の振る舞いのテストの層(期待する出力つきの `.scm`)はない。CLI とブラウザの UI のテストはない。最も深い再帰のテストは、末尾呼び出しの10万回(`evaluator.test.ts:399-413`)。`examples/` の22本の `.scm`(全部を走らせる `run-all.scm` を含む)は、テストとして走らせていない。

### 4.16 Web の実行環境(`web-runtime.md`)

| 項目 | いまの状態 | 根拠 |
| --- | --- | --- |
| 手段 | WASM にしない。言語が JavaScript になって、そのままブラウザで動く。`packages/web` が、Vite と React で core をブラウザに載せている | 1章 |
| 実行の場所 | 画面のコンポーネントの中で `Interpreter` を作り、画面のスレッドで評価する。Worker は使っていない。終わらないプログラムはタブを止める(推測。コードから。ブラウザでは確かめていない) | `packages/web/src/App.tsx:41` |
| core の Node の API | `process.stdout?.write` と `process.exit`(`typeof` で守っている)がある。`process.stdout?.write` は、`process` が無い環境では `process` の参照で失敗する(推測。コードから) | `packages/core/src/port.ts:50`、`56`、`primitives.ts:206`、`215`、`1664` |
| 依存 | React と Vite は `packages/web` の `package.json` にだけ書かれ、core と cli の `package.json` には無い。ただし、リポジトリは npm のワークスペース(ルートの `package.json` の `workspaces`)で、ロックファイルはルートの `package-lock.json` の1つだけである。React もこのロックファイルに載る。CI のジョブはどれもルートで `npm ci` を走らせるので、ネイティブ版のジョブも Web 版の依存を入れる。`web-runtime.md` の「2. 依存」(Web 版の依存を Web 用のディレクトリのロックファイルに閉じ、ネイティブ版のジョブは入れずに走らせる)とは違う | `package.json:4`、`package-lock.json`、`.github/workflows/ci.yml:26`、`44`、`63`、`packages/web/package.json:10-21` |

WASM は要件にしない。`web-runtime.md` の評価の契約は、core を JavaScript のモジュールとして Worker の中で動かして満たす。評価器は、ネイティブ版(Node.js の CLI)と同じ core を使う。core から Node の API を除き、入出力はポートの抽象を通す。Web 版の依存を、ワークスペースとルートのロックファイルから外し、Web 用のディレクトリの `package.json` とロックファイルに移す(ワークスペースから外すか、Web 版を別のディレクトリに置くかを計画で決める)。このとき、`packages/web/package.json:11` の `"@sucheme-ts/core": "*"` を残さない。ワークスペースの外では、npm がこの名前を公開のレジストリに探しに行き、同じ名前の他人のパッケージを取り違えて入れる入口になる。core は、`file:` の参照で指す。`file:` は core のディレクトリへのリンクになり、core の型は `packages/core/package.json:6`、`:10` のとおりビルドの成果物(`dist/`)を指すので、Web 版の CI では、Web 版の `tsc` の前に core をビルドする手順を書く(`npm ci --ignore-scripts` は core をビルドしない。Web 用のディレクトリの `npm ci` は、リンクした core の依存(`packages/core/package.json:19-23` の `typescript` など)を入れないので、core のビルドの前に、ルートのロックファイルから core の依存を入れる手順も書く。ルートの `npm run build` の順序の問題は `ai-setup.md` の表にある)。依存の行を消して `packages/web/vite.config.ts:12` の alias だけで読む形は、Web 版のビルドの `tsc`(`packages/web/package.json:7`)が alias を知らずに名前を解決できないので、選ぶなら tsconfig の `paths` も足す(推測。計画で確かめる)。画面に React と Vite を続けて使うか、依存の無い画面に替えるかを、計画で決める(`web-runtime.md` の「2. 依存」は、UI の依存を要るときだけ足すとする)。`features` に足すフィーチャの名前(`wasm` ではない)を ADR で決める。

### 4.17 利用者向けの文書(`manual.md`)

| 部 | いまの状態 |
| --- | --- |
| チュートリアル | `docs/TUTORIAL.md`(1819 行)の1ページ。例に期待する出力が無く、検査されていない |
| ユーザーガイド | 無い。`README.md` と `docs/ONBOARDING.md` に使い方がある |
| リファレンス | 無い。準拠の状況は `docs/R5RS-STATUS.md` にある(R5RS か R7RS の項目の一覧で、ライブラリごとの索引ではない) |
| プログラム集 | `examples/` に 22 本の `.scm`(`run-all.scm` を含む)。期待する出力のファイルは無く、CI で走らせていない |

使える部品: いまのチュートリアルとプログラムは、新しい文書の下書きになる。ただし、例の期待する出力は、目標の水準の処理系の出力で書き直し、検査のスクリプト(`doccheck/`)で確かめてから入れる。いまの文書の扱い(移す、残す、消す)は、フェイズ0の計画で決める。

## 5. 堅牢さと正しさの具体的な欠陥

5章は、4章に書いたもの以外で見つけたものを並べる。

| 欠陥 | 根拠 | 確かめた入力と結果 |
| --- | --- | --- |
| 出力の欠け | `process.exit` を、ファイルの誤りの後(`index.ts:366`)と `exit`(`primitives.ts:1665`)で呼ぶ。Node の文書は、POSIX でパイプへの `process.stdout` の書き込みが非同期であり、`process.exit` が書き込みの完了を待たないと書いている | 820万バイトを書いてから `(exit 0)` するプログラムを、読むのが遅いパイプにつなぐと、64944 バイトしか届かない。誤りで止まる場合も同じ。ファイルへのリダイレクトでは欠けない |
| 黙った桁あふれ | `types.ts:35-39` | 4.5 の表 |
| 例外の値の文字列化 | `evaluator.ts:794-796` | `(guard (e ((symbol? e) 'sym) ((string? e) 'str)) (raise 'boom))` が `str` |
| `guard` が脱出を横取り | `evaluator.ts:793-801` | 4.2 |
| `parameterize` が何もしない | `evaluator.ts:344-354` は束縛のリストを読んで捨て、本体だけを評価する。`make-parameter` は変換の手続きを無視する(`primitives.ts:1671-1684`) | `(make-parameter 10 (lambda (x) (* x 2)))` の値が `10`、`parameterize` の中でも `10` |
| 循環での停止しない処理 | `primitives.ts:714-725` ほか | 4.12 |
| 文字の不正な値 | `primitives.ts:1052-1058`、`1076-1078` | 4.6 |
| `#!` の行の読み捨て | `lexer.ts:89-93` は `#!` から行末までを読み捨てる | `#!fold-case` の効果がなく、同じ行の続きの式も消える(確かめた) |
| `#;` を読めない | `lexer.ts:208-210` は `#` の後を記号として読み、`;` が行の注釈になる | `comments` のプローブ、6.13 の節 |
| 計算量 | `read`(4.9)、`string-set!` が文字列全体を作り直す(`primitives.ts:922-934`)、変数の参照が毎回環境の鎖を名前で辿る(`environment.ts:12-20`)、特殊形式を評価するたびに `listToArray` で配列を作る(`evaluator.ts:85` など) | `read` 以外は性能の問題で、正しさは保つ |
| ビルドの順序 | ルートの `npm run build` は、ワークスペースを名前の順(cli、core、web)にビルドする | 新しい checkout で `npm run build` を走らせると、cli の `tsc` が `@sucheme-ts/core` の型を見つけられず、終了コード 2(確かめた)。2回目は通る。README と ONBOARDING の手順はこの形 |
| ブラウザでの `process` | `port.ts:50`、`primitives.ts:206` などが `process.stdout?.write` を呼ぶ。`?.` は `process` 自体がない場合を守らない | ブラウザで `write-string` などを呼ぶと `ReferenceError` になる見込み(推測。ブラウザでは確かめていない) |

## 6. 開発の基盤の状態

| 項目 | 状態 |
| --- | --- |
| 依存の導入 | `npm ci`(CI)。`npm ci --ignore-scripts` でも、下の各コマンドが通る(npm 11.21.2 と 10.9.9 で確かめた) |
| 単体テスト | `npm test --workspace packages/core`(`vitest run`)。147 件、約1.3秒(確かめた) |
| リント | `npm run lint`(`biome check .`)。29 ファイル、指摘なし(確かめた) |
| 型検査 | `npm run typecheck --workspace packages/core`(`tsc --noEmit`)。core だけ。cli と web の型検査は、ビルドの中の `tsc` だけ |
| ビルド | CI は core、cli、web の順に個別に走らせる(`ci.yml:65-72`)。この順なら新しい checkout でも通る(確かめた)。ルートの `npm run build` は新しい checkout で失敗する(5章) |
| CI | `ci.yml` に lint、test、build の3ジョブ(build は前の2つの後)。push(`main`、`copilot/**`、`feature/**`)と `main` への PR で走るので、PR のブランチでは2回走る。`release.yml` は `v*.*.*` のタグで、テスト、ビルド、`npm pack`、GitHub のリリースの作成 |
| CI のセキュリティ | アクションをタグで指定(SHA で固定していない)、`persist-credentials: false` なし、`release.yml` は `contents: write` を全体に付ける。詳細は `ai-setup.md` |
| Dependabot | `.github/dependabot.yml` がない。それでも Dependabot の依存の更新の PR(#5〜#7)がマージされている。設定ファイルなしで来るのはセキュリティの更新なので、その経路だと推測する(リポジトリの設定は確かめていない) |
| 受け入れテスト | ない |
| 版とリリース | `0.1.0`。タグとリリースはない。版の値が `package.json` と CLI の定数(`index.ts:25`)の2か所にある |
| 文書 | `README.md`、`docs/SOW.md`、`docs/ONBOARDING.md`、`docs/TUTORIAL.md`(1819 行)、`docs/R5RS-STATUS.md`、`docs/adr/0001`〜`0004`、`examples/README.md`。どれも「R5RS 完全準拠」を前提にしており、実態と食い違う(例: `R5RS-STATUS.md:44` と `:290` は `parameterize` を実装済み、`:39` は `call-with-current-continuation` に実装済みの印を付ける(注記は「エスケープ継続のみ」))。ADR 0003 は、`call/cc` が脱出だけであることを決定として書いている |
| エージェント向けのファイル | ない(`ai-setup.md`) |

## 7. 進め方への示唆

### 7.1 R7RS を直接の目標にするか

推奨: R7RS を直接の目標にし、土台から積む(`phases.md` の前提どおり)。

理由:

- いまの水準を先に上げる価値のある層がほとんどない。評価器(ホストの再帰と脱出だけの継続)、数(倍精度だけ)、文字列(符号単位)、マクロ(非衛生)、ポート(大域の変数と出力の上書き)の5つが、どれも目標の形と違い、部分的に直すと作り直しのときに捨てることになる。
- いまの合格の多く(`core`、`tco`、6.1、6.3、6.5 など)は、どの形の評価器でも最初に通るものである。新しい土台で取り戻すのは早い。
- 深さ約920の上限は、ほかのどのテストの書き方にも影響する(テストの道具の `test` の入れ子や、Scheme で書いた標準ライブラリの再帰)。土台の前に機能を積むと、この上限の回避が各所に入る。

### 7.2 評価器を作り直すか

| 選択肢 | pros | cons |
| --- | --- | --- |
| A. 継続を明示的なデータにする機械(`architecture.md` 1章)を TypeScript で書き、評価器を置き換える | 再入できる継続、100万段の深さ、歩数で区切る評価、ブラウザのイベントループへの載せ方が、同じ形から出る。判別共用体でフレームの種類を網羅できる | 作り直しの量が最も大きい。木を辿る形より遅くなりうる(フレームの確保が増える) |
| B. いまの木を辿る評価器を残し、トランポリンを広げる | 変更が小さく、いまのテストがそのまま使える | 再入できる継続と深い再帰を満たせない(`architecture.md` が退ける形)。`call/cc` の要求で結局作り直す |
| C. 前処理で中間表現か JavaScript の関数に変え、その上で CPS とトランポリンで回す | A より速くできる余地がある | 継続、歩数、誤りの位置を全部の形に通す設計が A より難しい。生成した関数のデバッグがしにくい |
| D. バイトコードの仮想機械(明示的なスタック) | 速くなりうる | 再入できる継続のために、スタックの複写かセグメント化が要る |

推奨は A。展開器を評価器から分け、展開した結果を、変数を解決済みの中間表現にしてから機械に渡す。リーダ、プリンタ、`equal?` も作業スタックで書き直す。CLI、ブラウザの UI、Vitest の構成、npm のワークスペースは残せる。値の型は、4.4 の問題を直したうえで、判別共用体の形を引き継げる。

### 7.3 TypeScript と Node.js で生かす強みと、注意する特性

ここに書く宿主の振る舞いは、断りがない限り、この環境(Node 22.23.5、TypeScript 5.9.3)で実際に走らせて確かめた。

生かす強み:

- 判別共用体と `never` による網羅の検査: すでに `types.ts:270-272` で使っている。値の種類、フレームの種類、組み込みの手続きの失敗の種類を閉じた共用体にし、`switch` の最後に `never` の代入を置く。`as` による型の付け替え(レコードの実装の `as SchemeVal & {...}` など)は網羅の検査を壊すので、使わない規則にする。
- `BigInt`: 標準の多倍長整数である。`tsconfig.base.json` の `target: ES2022` のままで使える(`target` を ES2019 にすると、`tsc` が「BigInt literals are not available when targeting lower than ES2020」(TS2737)を出す)。`2n ** 100n` は正確に計算でき、`-7n / 2n` は `-3n`(0への切り捨て)、`-7n % 2n` は `-1n`。`number` と `BigInt` を混ぜた演算は `TypeError` になるので、数の演算は1か所(数の層)で型をそろえる。有理数は標準にないので、`BigInt` の上に自前で作るか、依存を足す(ADR)。小さい整数は `number` のまま持ち、`Number.isSafeInteger` の範囲を出たら `BigInt` に移し、収まれば戻す、という正規化が速さに効く見込み(未測定)。
- 浮動小数点の印字: `Number.prototype.toString` は、往復できる短い桁を返す(`0.1` は `"0.1"`)。この桁だけを借り、小数点(`100` を `100.0`)、指数の形(`1e+21`)、`-0.0`(`(-0).toString()` は `"0"`。`Object.is` で見分ける)、`+inf.0` などは自分で書く。
- 文字の属性: 正規表現の `\p{...}`(`u` フラグ)で、`/\p{L}/u.test("Λ")`、`/\p{Nd}/u.test("๐")` が真になる。`char-alphabetic?`、`char-numeric?` などに使える。`digit-value` と単純な大文字小文字の写像、畳み込みは標準の API にないので、UCD から作った表が要る(`architecture.md` 10章)。
- GC: 追跡型なので、循環するごみは回収される。`WeakRef` と `FinalizationRegistry` で、シンボルの表を弱く持つこともできる(使うなら ADR)。
- 2つの実行環境: core をブラウザでも動かせる構成(`packages/web`)が既にある(4.16)。歩数で区切る評価(`goal.md` 4章)は、ブラウザのイベントループの上で、画面を固めずに評価を進める土台にもなる。core は `process` などの Node の API に触れない規則にし、入出力はポートの抽象を通す。

注意する特性:

- スタックの深さ: Node の JavaScript のスタックは、V8 の `--stack-size` の既定値 984 KB(`node --v8-options` の表示)で決まり、OS のスタックの上限(受け入れテストでは 8 MiB)と別である。`--stack-size` は nodejs.org の CLI の文書の「Useful V8 options」に載っていない。この値を OS のスタックより大きくすると、Node が `RangeError` でなくセグメンテーション違反(終了コード 139)で落ちる(`--stack-size=50000` で深さ10万の再帰を走らせて確かめた)。深い再帰は、起動のオプションでなく、ホストの再帰を残さない設計で満たす。
- 末尾呼び出し: V8 は末尾呼び出しの最適化をしない。strict モードの JavaScript で末尾の位置の自己再帰を100万回すると `RangeError` になる(確かめた)。末尾呼び出しは機械の形で作る。
- 整数の幅: `number` の整数は `Number.MAX_SAFE_INTEGER`(2^53 - 1)までしか正確でない。ビット演算(`|0`、`>>`)は32ビットに切り詰める。添字や長さ以外に `number` の整数演算を使わない。
- 文字列の表現: JavaScript の文字列は UTF-16 の符号単位の列で、`"\u{1F600}".length` は `2`、`[..."\u{1F600}"].length` は `1`、`"\u{1F600}".codePointAt(0)` は `128512`。文字を符号単位で扱う API(`charCodeAt`、`String.fromCharCode`、添字 `s[i]`)を使わず、`codePointAt`、`String.fromCodePoint`、`for...of` を使う。`string-ref` を定数時間にするには、文字列の表し方(ASCII だけなら JavaScript の文字列のまま、そうでなければコードポイントの配列にする、など)を設計で決める(`architecture.md` 10章)。
- 大文字小文字: `toUpperCase` と `toLowerCase` は完全な写像で、長さが変わる(`"ß".toUpperCase()` は `"SS"`、`"İ".toLowerCase()` は2符号単位)。文字の手続きには使えない。文字列の手続き(`string-upcase` など)には使えるが、R7RS の期待と合うかを準拠テストで確かめる。
- 標準出力: Node の文書(`process` の「A note on process I/O」)によると、`process.stdout` への書き込みは、ファイルと POSIX の端末では同期、POSIX のパイプでは非同期である。また `process.exit()` は保留中の書き込みを待たない、と書いている。終了は `process.exitCode` を設定して自然に終わらせるか、書き出しを同期にしてから終える(5章の欠け)。
- 例外の機構: JavaScript の例外を Scheme の制御(継続、`raise`)に使うと、`try ... catch` がすべてを捕まえて意味が混ざる(4.2 の `guard` の横取り)。例外は処理系の外の失敗だけに使い、`catch` では型で絞る。

## 8. フェイズ0で整えるべきこと

- 実行環境の版の固定: `package.json` の `engines` と `.nvmrc`(または CI の `node-version-file`)で Node の版を決める。CI の Node 20 は EOL なので上げる。
- npm の版: 依存の待ち期間の設定 `min-release-age` は npm 11.10.0 で入った(npm のリリースノート)。Node 22.23.5 に付く npm 10.9.9 は、この設定を黙って無視する(確かめた)。CI と手元の npm を 11.10 以上にし、CI で版を確かめる(`ai-setup.md`)。
- ロックファイルどおりの導入とインストールスクリプトの停止: `npm ci --ignore-scripts`(または `.npmrc` の `ignore-scripts=true`)。
- ビルドの順序: ルートの `npm run build` が新しい checkout で失敗するのを直す(ワークスペースの順を明示する、または TypeScript のプロジェクト参照で `tsc -b` にする)。README と ONBOARDING の手順も合わせる。
- 受け入れテストを CI に入れる: ビルドの後で、CLI を絶対パスで渡す(`ai-setup.md`)。結果の JSON を成果物に残し、基準値からの後退で赤にする。基準値は `--no-prelude` で取り直して記録する(2章の値は出発点の参考)。手順は `../common/process.md` の「5. 受け入れテストと CI」。
- ベンチマークの基準値を CI と同じ条件で測り、記録する。
- Scheme の振る舞いのテストの層を作る(期待する出力つきの `.scm` を CLI で走らせる)。`examples/` を走らせるかも決める。
- CLI の出力の特性化テスト: セッションを切り出す前に、いまの REPL とファイルの実行の出力を固定する(`architecture.md` 13章)。
- 文書の現状の訂正: README、`docs/R5RS-STATUS.md`、`docs/SOW.md` の「R5RS 完全準拠」などの記述を、2章の測定に合わせて直すか、目標水準の文書へ案内する。ADR 0003(脱出だけの継続、トランポリン)は、評価器を作り直す ADR で置き換える(非推奨にする)。
- 版の値を1か所にする(CLI の `--version` を `package.json` から読む)。
- `npm audit` の high の勧告(`picomatch`)を、待ち期間を守って更新する。
- エージェント向けのファイル、Dependabot、CI のセキュリティの設定は、`ai-setup.md` を参照する。
