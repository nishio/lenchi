# Log

Ingest / Query / Lint の時系列ログ。`## [YYYY-MM-DD] {ingest|query|lint} | 概要` の書式で1エントリ1行を起点に追記する。

## [2026-12-31 14:38] lint | 引用を raw と機械で突き合わせ、原文とずれた 4 頁を直した

- 範囲: 全ページの `>` の引用のうち、raw に近い文があるのに一致しないもの 7 件。ほかの点検はしていない
- [ブロードリスニング](concepts/ブロードリスニング.md): 著者の「〜だと思う」「〜とは異なるかもね」の留保が落ちていたので原文に戻した
- [Day 12](timeline/Day12.md): 省いた箇所に（中略）を付け、つなぎ直していた文を原文の箇条書きに戻した
- [思考の熟成](concepts/思考の熟成.md): 箇条書きを文につないだ要約だと明記した
- [MindTrellis](entities/MindTrellis.md): 「論文より」としていた文は、GPT のサーベイの文だったので出どころを直した
- 残り 2 件（第二部、ConnectingDots）は、英語の用語を頁へのリンクに替えた、頭の語の表記の違いだけで、触っていない

## [2026-12-11 02:22] lint | 12-10 に入った 5 月の ingest と timeline の新頁を点検。直すもの無し

- 範囲: 前回 lint（12-04）以降の変更＝12-10 の 4 commit（2026-05-08 の ingest 4 回分＝概念頁 8・人物頁 2 ほか、[今の技術で容易に作れる範囲の記録](timeline/今の技術で容易に作れる範囲の記録.md)）
- 機械 lint（Markdown の相対リンク基準）: 77 頁、inbound 0 の頁 0、壊れた相対リンク 3。うち 2 件は前回から残している [第二章](chapters/第二章.md) の `Day1Kozaneba` / `Day3Kozaneba`、1 件は log 内の記憶ファイルへのリンクで、どちらも触らない
- 新しく入った概念頁・人物頁は index と他の頁（[常緑のノート](concepts/常緑のノート.md)・[エンジニアの知的生産術2018](entities/エンジニアの知的生産術2018.md)・[未解決の問い](questions/未解決の問い.md) など）から張られていて、孤立は無い。12-04 の lint で外した [学びのサイクル](concepts/学びのサイクル.md) へのリンクは 12-10 に戻され、[認知的オフロード](concepts/認知的オフロード.md) の lint 印もその経緯に書き換わっている
- 意味的: 新しい矛盾・古くなった記述は見つからなかった

## [2026-12-10] file back | 「今の技術で容易に作れる範囲の記録」を timeline に作った

- 著者の 2026-12-05 の話（容易な範囲を調べる試行錯誤は、分かったところで知識を得たプロジェクトとして区切れる）を受けて、区切ったときの 1 件を置くページを作った: [今の技術で容易に作れる範囲の記録](timeline/今の技術で容易に作れる範囲の記録.md)。著者「わからんけどやっていいよ」（2026-12-10）
- 最初の 1 件は Kozaneba の保存の直しを Lean と Quint で確かめた回（2026-12-09、PR #159〜#161）
- 2026-05-08 の著者の見解（賞味期限の短い環境依存知識は本論に入れない、Q4）と同じ種類の知識なので、本論ではなく時点の記録として置いた。index の timeline の節に 1 行、CLAUDE.md に書き方を足した

## [2026-12-10] ops | 2026-05-08 の ingest 4 回分が Mac に未 commit で残っていたので commit した

- 西尾の横断の作業場（非公開）からの点検で、Mac の clone が origin を pull できずに止まっていて見つかった。西尾「その方針で進めて」
- 入れたもの: 概念頁 8（IncrementalReading、学びのサイクル、常緑のノート、復習のための教材を作る、比較して学ぶ、氷山モデル、耕す・芽生える・育てる、U曲線・枠を手放す）、人物頁 2（AndyMatuschak、PiotrWozniak）、エンジニアの知的生産術2018・未解決の問い・index・CLAUDE.md の更新、raw の GPT との対話 2 つ。下にある 2026-05-08 の 4 項がその作業
- 入れなかったもの: 前著の PDF 原本 `raw/intellitech.pdf`（public repo なので。`.gitignore` に `raw/*.pdf`）。手元で消されていた `raw/a.txt` は戻した（消すつもりだったかの記録が無い）
- 12-04 の lint で外した [学びのサイクル](concepts/学びのサイクル.md) へのリンクを、頁が入ったので [認知的オフロード](concepts/認知的オフロード.md) に戻した

## [2026-12-04 03:01] lint | 壊れた相対リンク 2 件を直す（Day9 講演の行き先、未作成の学びのサイクル）

- 機械 lint（Markdown リンク基準。森共通の lint_wiki.py は wikilink 基準なのでこの wiki では孤立・type 欠落が全件に出るが無意味）: 66 頁、inbound 0 の頁 0、index 未登録 0、壊れた相対リンク 5。
- [questions/未解決の問い.md](questions/未解決の問い.md) Q9: `Day9-講演.md` → `../timeline/Day9-講演.md`。
- [concepts/認知的オフロード.md](concepts/認知的オフロード.md): 2026-09-27 ingest で張った `学びのサイクル.md` は頁が無い。リンクを外し lint 印で概念頁の候補と書いた（作るかは ingest で判断）。
- 残したもの: [chapters/第二章.md](chapters/第二章.md) の `Day1Kozaneba` / `Day3Kozaneba` は Cosense ページ名らしい拡張子なしの相対リンクで、どこへ向けるかは判断が要るので触らない。本 log の 2026-09-27 entry 内の同じ切れたリンクは log なので触らない。
- 意味的: 前回 lint（2026-05-08）以降の 09-27 ingest・09-30 横断照合・10-01 更新を見た。新たな矛盾は見つからなかった。

## [2026-10-01] filing-back | Kozaneba の方針と青山柊太朗の専攻を更新

- [entities/Kozaneba.md](entities/Kozaneba.md): 2026-05-08 の著者見解（新しいものが作られるべき）の後に、2026-05-16 に現行改造と新規開発の並行を選んだこと（非公開の Kozaneba の開発記録による）を付記。wiki森の横断照合（2026-09-30）での任意の追記
- [entities/青山柊太朗.md](entities/青山柊太朗.md): 専攻を「コンピューターサイエンスと政治学」に更新。本人の現在のプロフィール（Substack「CS & Political Science at Columbia.」）とブロードリスニング本の著者紹介による。2024 年の自己紹介（raw）の副専攻 哲学は経緯として残した

## [2026-09-30] filing-back | wiki森の横断照合で見つかった食い違い 3 件を修正

- wiki森の public wiki 12個を grasp `cross-project-spreads` で同名 handle ごとに束ね、Gemini（3.8 Flash medium / 3.1 Pro）に wiki をまたぐ食い違いを挙げさせ、Claude が原文と照らして判定した（2026-09-30、galleria の taskF）。Gemini の修正案はそのまま当てていない。3 件とも同じ wiki の中で、後から足した節に前の節が追従していなかった形。
- [entities/Kozaneba.md](entities/Kozaneba.md): 「既知の限界」の「LLM に渡すワークフローは未解決」に、Day 16 の JSON 方針（同頁の下の節）への参照を付記。
- [concepts/ConnectingDots.md](concepts/ConnectingDots.md): 冒頭の「三層構造」を、次の節の 4 層（Dots / Relations / Stories / Views）に揃えた。
- [entities/デジタル民主主義.md](entities/デジタル民主主義.md): 「要 ingest 検討」を、2026-05-02 解決（[解決済みの問い](questions/解決済みの問い.md) Q14）への参照に差し替え。

## [2026-09-27] ingest | 稲田友「認知的オフロードのパラドックス」(note) を概念ページ化

- Source: https://note.com/u17da/n/n85f5622d51f6 （2026-07-19、無料記事。全文は他者の著作物で repo が public のため raw に置かない）
- 新規: [concepts/認知的オフロード.md](concepts/認知的オフロード.md) — Kosmyna 2025 / Gerlich 2025 / Wang & Zhang 2026 / Bastani 2025 と U 字の三ゾーン、[学びのサイクル](concepts/学びのサイクル.md) の「そのまま使う vs 吟味する」分岐・[異知性コミュニケーション](concepts/異知性コミュニケーション.md)・[自分に対する批判的思考](concepts/自分に対する批判的思考.md) への接続、西尾 Cosense の先行思考3件（自分でやった方が早い病 / GTDとKJ法のアナロジーの言語化 / 灘校土曜講座2014）
- 一次ソース突合で記事から直したもの: U 字は Hardman の分析ではなく Wang & Zhang 自身の事後分析（Hardman ブログの記述）。Lodge & Loble の「有害でも有益でもなく余力の使い道で決まる」はUTSリリースに無い（報告書本体は未読）。MIT 研究の第4セッションは18人。U 字の知見は大学生の自己報告調査由来で、小中学生の政策論への接続は記事側の拡張
- 未確認のまま: Wang & Zhang 本文（出版社のボット遮断で abstract のみ）、Gerlich 原著、ノルウェーの年齢段階制、日経記事
- 森では「認知的オフロード」「認知負債」「Bastani」ともに 0 hit（wiki_search）。本体 Cosense にも語は無い

## [2026-05-08] ingest | Evergreen Notes (Matuschak) と Incremental Reading/Writing (Wozniak) を ingest

- Source: `raw/2026-05-08-evergreen-notes-GPT.txt`（Evergreen Notes 解説、151行）, `raw/2026-05-08-incremental-reading-GPT.txt`（IR/IW 解説、129行）
- 経緯: [Q27](questions/未解決の問い.md) の ingest 待ち #2（SuperMemo IR）と #3（Evergreen Notes）に対応する素材を著者が raw に追加。**これで Q27 の3つの ingest 待ちすべてが完了**
- 新規ページ:
  - [concepts/常緑のノート.md](concepts/常緑のノート.md) — Matuschak の Evergreen Notes。**重要発見**: LENCHI Wiki が Evergreen Notes 原則をほぼ全項目（atomic / concept-oriented / densely linked / associative > hierarchical / write for self）で**暗黙に運用していた**ことを対応マップで明示化。LENCHI 独自貢献（二層分離 / 後段としてのWiki / Wikiの人格化）が LLM 時代の追加層として位置付けられた
  - [concepts/IncrementalReading.md](concepts/IncrementalReading.md) — Wozniak の IR/IW。**Q27 Q-tracking 再設計の直接の参照点**として、現行 LENCHI 二分法 → IR priority queue+復習間隔への対応表を整理。LENCHI 三層構造（chapters/questions/concepts）と IW（ARTICLE/TO DO/中間素材）の写像も明文化
  - [entities/AndyMatuschak.md](entities/AndyMatuschak.md) — 短い entity（Quantum Country, Orbit, notes.andymatuschak.org）
  - [entities/PiotrWozniak.md](entities/PiotrWozniak.md) — 短い entity（SuperMemo, SM-2, IR/IW、批判的視点）
- 既存ページ更新:
  - [questions/未解決の問い.md](questions/未解決の問い.md) Q27 — ingest 待ち #2 と #3 を取得完了に。**「3つすべての ingest 完了。試作は著者指示により行わない。設計見取り図のみ整理」**を明記
  - [index.md](index.md) — 新概念2件・新 entity 2件・新 raw 2件を登録
- 設計判断:
  - **LENCHI Wiki = Evergreen Notes の (LLM 時代版) 実装** という認識が今回の ingest で確立された。今後この対応を意識的に運用することで、Matuschak 側の知見を吸収しやすくなる
  - 著者保留点（穴埋め変換にしっくりこない）への LLM 時代の応答候補を [IncrementalReading](concepts/IncrementalReading.md) に書いたが、**試作はしない**（著者指示）。関係性を記録するに留める ([feedback memory](../../../.claude/projects/-Users-nishio-lenchi/memory/feedback_relations_over_drafts.md) 参照)
  - 既存概念ページ（[想起の設計](concepts/想起の設計.md)・[後段としてのWiki](concepts/後段としてのWiki.md)・[復習のための教材を作る](concepts/復習のための教材を作る.md)）への深い書き換えは行わず、新概念ページから前者へリンクする形で連関を記録（同じく feedback memory に従う）

## [2026-05-08] ingest | 前著(2018) Ch4「復習のための教材を作る」を概念ページ化

- 経緯: 前 ingest で「読みの深さ十分か？」と確認したところ、著者が「**Ch4 後半（特に Incremental Reading・人に教える・レバレッジメモ）は LENCHI 後段としてのWiki と直結しそう、いいね**」と GO サイン
- 読み直し: 印刷 pp.137〜141（PDF 155〜159）。**当初のサンプリング読みでは見落としていたが、本書 p.139〜140 に Wozniak の Incremental Reading が著者の保留点付きで紹介済み**だったことを発見 — Q27 ingest 待ち #2 が部分的にここで満たされている
- 新規ページ:
  - [concepts/復習のための教材を作る.md](concepts/復習のための教材を作る.md)（Ch4 pp.137〜141）— 著者が「読書の目的として一番のお勧め」と明言する3段階の進化（レバレッジメモ→IR→人に教える）。LENCHI [後段としてのWiki](concepts/後段としてのWiki.md)・[ナラティブの価値](concepts/ナラティブの価値.md)（二層分離）・[社会的トリガー](concepts/社会的トリガー.md) の本書側ソース
- 既存ページ更新:
  - [entities/エンジニアの知的生産術2018.md](entities/エンジニアの知的生産術2018.md) — 概念ページ化済みリストに追加
  - [index.md](index.md) — 新概念を追加登録
  - [questions/未解決の問い.md](questions/未解決の問い.md) Q27 ingest待ち #2 — Wozniak IR を「**部分対応**」に格下げ。著者の保留点（IRの十分濃縮メモへの対応未解決、穴埋め変換へのしっくりこなさ）をそのまま LENCHI の問いに昇格できることを記録
- 設計判断:
  - 本書のレバレッジメモ3デメリット（文脈分離・量増加・読み返し設計失敗）と、LENCHI の二層分離（raw/wiki）+ 相互リンク + 出典セクションの設計が **直接の解になっている** ことを概念ページに明記。これは LENCHI Wiki 自体の設計合理性の本書側根拠
  - **AI が「関係しそう」と感じた連関を記録すること自体に価値がある**（著者からの本セッションのフィードバック）。Ch4 後半→後段としてのWiki の連関は、ドラフトに昇華させる前にこの概念ページとして関係性を記述として残した

## [2026-05-08] ingest | 前著(2018) Ch1/Ch6 由来概念を 4 件切り出し

- 経緯: 前 ingest で entity 末尾に「保留」として並べていた5候補について、著者が「**自分経営戦略以外は現時点でも有用**」と判断。Ch7 自分経営戦略のみ保留にし、4 件を概念ページとして独立化
- 新規ページ:
  - [concepts/比較して学ぶ.md](concepts/比較して学ぶ.md)（Ch1 pp.39〜43）— 「同じ」と「違う」の間に注目する弁証法。LLM 時代の更新: 異知性コミュニケーション・Wikiの人格化・フラクタル要約・思考の熟成 と接続
  - [concepts/耕す・芽生える・育てる.md](concepts/耕す・芽生える・育てる.md)（Ch6 pp.181〜186）— Young/川喜田/Scharmer から抽出された3フェーズ。「**芽生えは管理できない**」が中核命題。創発的アプローチの上流
  - [concepts/氷山モデル.md](concepts/氷山モデル.md)（Ch6 pp.188, 200〜207）— Polanyi 暗黙知の3層図解。中間層「公共の言葉と私的な言葉」が LLM 時代の鍵。まだ言語化できない近さの上流
  - [concepts/U曲線・枠を手放す.md](concepts/U曲線・枠を手放す.md)（Ch6 pp.185, 189〜190, 211）— Scharmer U理論。Voice of Judgement/Cynicism/Fear の3壁。自分に対する批判的思考の上流。**LLM が変えにくい中核は Sensing→Presensing**
- 既存ページ更新:
  - [entities/エンジニアの知的生産術2018.md](entities/エンジニアの知的生産術2018.md) — 「概念ページ化保留」セクションを「化済み」+「保留（自分経営戦略のみ）」に書き換え
  - [index.md](index.md) — 新概念4件を追加登録
- 設計判断:
  - **PDF ページ番号と印刷ページ番号にオフセットがある**（PDF page = 印刷ページ + 18）。今後 `raw/intellitech.pdf` を引くときは印刷ページ + 18 で参照する。本ログ・各概念ページの引用ページ番号は **印刷ページ番号** で統一
  - Ch7「自分経営戦略」を保留にした理由: 本書 [overview](overview.md) で「特定の期日までに書籍を出すプロジェクトではない」「想定読者は10年後に改訂版を出すかもしれない自分」と再定義済みであり、職業選択戦略としての「自分経営戦略」は LENCHI の現運用に直接効かない。**LLM 時代の「何を学ぶかは事後的に決まる」議論として再評価する余地はある**（[Q15](questions/未解決の問い.md) 関連、必要時に切り出す）

## [2026-05-08] ingest | 前著『エンジニアの知的生産術』(2018) PDF 原本 ingest

- Source: `raw/intellitech.pdf`（273ページ、2018年8月刊、技術評論社 WEB+DB PRESS plus シリーズ）
- 経緯: LENCHI overview と第一章は本書を「**問い直す対象**」と位置づけているが、これまで [entities/エンジニアの知的生産術2018.md](entities/エンジニアの知的生産術2018.md) は Scrapbox メモ（章番号や構成）に基づく暫定情報のみで「詳細は要原典確認」と注記されていた。著者が PDF を `raw/` に追加したため正典化
- **章構成の訂正**: 既存 entity ページは6章構成として記述していたが、PDF 原典では **7章構成**。第1章「**新しいことを学ぶには**」（学びのサイクル本体、p.1-47）が抜け落ちていた。各章番号も 1 ずつズレていたものを訂正:
  1. 新しいことを学ぶには（学びのサイクル）
  2. やる気を出すには
  3. 記憶を鍛えるには
  4. 効率的に読むには
  5. 考えをまとめるには
  6. アイデアを思い付くには
  7. 何を学ぶかを決めるには
- 既存ページ更新:
  - [entities/エンジニアの知的生産術2018.md](entities/エンジニアの知的生産術2018.md) — 章構成を PDF で全章検証、各章のキー概念を追加、LENCHI 概念との接続マップ（13行）を新設
  - [questions/未解決の問い.md](questions/未解決の問い.md) — Q27 ingest 待ちリスト #1（著者の Spaced Repetition 議論）を**取得完了**に更新
  - [index.md](index.md) — 新概念 [学びのサイクル](concepts/学びのサイクル.md) と新 raw `intellitech.pdf` を登録
- 新規ページ:
  - [concepts/学びのサイクル.md](concepts/学びのサイクル.md) — 情報収集→モデル化→検証の三要素。本書全体を貫く骨格、LENCHI overview の中心テーゼの基礎層
- 読み戦略: 273ページ全文ではなく、**目次（pp.i-x、xi-xviii）+ 各章の冒頭・本論の核心セクション + 章末まとめ** をサンプリング読み（約75ページ）。十分な再現性のために PDF 全体を raw として保存、本 entity ページが「目次的アクセスポイント」として機能する設計
- 概念ページ化保留（[entities/エンジニアの知的生産術2018.md](entities/エンジニアの知的生産術2018.md) 末尾に候補列挙）:
  - 比較して学ぶ（Ch1）／耕す・芽生える・育てる（Ch6）／氷山モデル（Ch6）／U曲線・枠を手放す（Ch6）／自分経営戦略（Ch7）
  - 必要になったタイミングで切り出す（[Q13/Q15](questions/未解決の問い.md)）

## [2026-05-08] ingest | Day 16 — 著者の包括フィードバック（5/7 電車移動中執筆）

- Source: `raw/2026-05-08-nishio-train-feedback.txt`（著者が 5/7 電車内で Wiki 全体を通読してまとめた所感・補足・再フレーミング・ingest 指示）
- 新規ページ:
  - [timeline/Day16.md](timeline/Day16.md) — 本セッション
  - [concepts/まだ言語化できない近さ.md](concepts/まだ言語化できない近さ.md) — Kozaneba の独自ニッチを表す概念。意味関係の明示前の概念間距離
  - [concepts/分布としての他者.md](concepts/分布としての他者.md) — ブロードリスニングを狭く取り直した本書での扱い
- Q 状態変化（多数）:
  - **解決アーカイブへ**: Q8（プロセスログ：電子なら全部残す）、Q20（命名規約：二系統併存）
  - **部分対応に格下げ**: Q23（ConnectingDots 進捗追跡は不要、本書扱いは保留）
  - **著者見解追記**: Q4（サービス提供論はスコープ外）、Q6・Q7（LLM時代の新サービスが必要）、Q9（ingest着手予定）、Q10（JSON+Claude Code+視線エミュレーション）、Q21（分布としての他者へフォーカス）、Q22（Cosense比較も含めて拡張）
  - **新設**: Q27（Q tracking を Spaced Repetition / Incremental Reading 系に再設計）
- 既存ページ更新:
  - [entities/Kozaneba.md](entities/Kozaneba.md) — 新方針（JSON+視線エミュ）、道具世代交代の論点
  - [concepts/後段としてのWiki.md](concepts/後段としてのWiki.md) — 別表現「下流に永続記憶を置く」を冒頭に追加
  - [concepts/ブロードリスニング.md](concepts/ブロードリスニング.md) — 「分布としての他者へフォーカス」節、AI要約の進化と収束ムーブの位置づけ
  - [overview.md](overview.md) — 「初見不親切問題」自己観察を反映、サービス提供論スコープ外を明記
  - [index.md](index.md) — 新概念2件・Day 16・新raw・active件数（22）を更新
- Ingest 待ち（[Q27](questions/未解決の問い.md) に集約）:
  1. 著者の Spaced Repetition 議論（エンジニアの知的生産術より、raw に入っているか要確認）
  2. SuperMemo Incremental Reading
  3. 常緑のノート（Evergreen Notes）系議論
  4. 「収束ムーブ」概念（[分布としての他者](concepts/分布としての他者.md) と接続）
  5. 「Cosense 的とは何か」の言語化
- 設計判断:
  - 「下流に永続記憶を置く」は独立概念ページにせず、[後段としてのWiki](concepts/後段としてのWiki.md) の別表現として冒頭に追記（重複回避）
  - Q27 は当面「Spaced Repetition 再設計の方向性 + ingest 待ちリスト」のメタ Q として運用。再設計の実装は ingest 完了後に判断

## [2026-05-08] lint | Day 15 後の Wiki 健康診断と前向き整備

実施項目: 孤児ページ、古い主張、横断概念の逆リンク、章ドラフト鮮度、CLAUDE.md 観点拡充。

### 発見

- **A. 孤児ページなし**（最少 4 件、新規 Wikiの人格化／想起の設計含む）
- **B. 章ドラフト鮮度**: 前書き・第一章は Day 12 進展までで Day 15（記憶=想起の設計、やる気=プロジェクト停滞）への接続が未反映。第二部 導入章の見取り図に「想起の設計」が未登録
- **C. 横断的統合性**: [想起の設計](concepts/想起の設計.md) を「第二部の主要概念群を横断する整理」と位置づけたが、横断される側（後段としてのWiki、段階的開示、ナラティブの価値、RAG、フラクタル要約、思考の熟成、コンテキスト維持）の関連欄に逆リンクなし
- **D. 古い主張**: [overview.md](overview.md) の中間層議論が Q4「両論併記」前提のまま。Day 15 で「A 不要、B 優位」確定なので注記必要
- **E. Q (未解決の問い) 鮮度**: 最新（直近で Q24/Q25/Q26 新設、Q4 を部分対応へ、Q5/Q25 著者見解統合）
- **F. CLAUDE.md Lint 観点**: 想起の設計の四つの軸（discoverability / zoom / context preservation / latency tolerance）を運用評価指標として併用できる

### 実施した整備

1. 想起の設計を 7 つの横断概念ページの関連欄に逆リンク追加（後段としてのWiki / 段階的開示 / ナラティブの価値 / RAG / フラクタル要約 / 思考の熟成 / コンテキスト維持）
2. 章ドラフト 前書き・第一章 残課題に Day 15 進展への接続を追記
3. [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) の見取り図に「[想起の設計](concepts/想起の設計.md) としての LLM Wiki」節を追加
4. [overview.md](overview.md) に「中間層」節を新設、Day 15 で確定した「A 不要、B 優位」を反映
5. [concepts/Wikiの人格化.md](concepts/Wikiの人格化.md) の差分 2 節（運用文化）に **2026-05-07 補足** を追加。`nishio:` 撤回経緯と「ファイル境界 vs ファイル内境界」での分離設計の対比
6. [CLAUDE.md](../CLAUDE.md) の Lint 節に「想起の設計の四つの軸」を運用評価指標として追加
7. 本 Lint 結果を log.md に記録（このエントリ）

### 設計判断

- 想起の設計のメタ位置づけ（既存概念群を束ねる）を、横断される側からの逆リンクとして双方向に成立させた。これにより読者がどの概念から入っても想起の設計に到達できる
- `nishio:` プレフィックス撤回の経緯を **Wikiの人格化** ページに残すことで、「LENCHI と ConnectingDots の anti-misattribution 設計差」が後日参照可能になった

## [2026-05-07] ingest | raw/2026-05-07-nishio-Q4Q5コメント.txt を Wiki に反映

直前のセッションで raw 化した著者の Q4・Q5 直筆コメントを、AI による合成知の形で wiki 側に反映：

- **Q4**: 「A は不要、B が優れている」を著者見解として明記、残課題はサービス提供（範囲・課金）論に整理。**部分対応** に格下げ
- **Q5**: 「アイデア → 実行可能なネクストアクション分解」の枠組みを著者見解として記録。**ボトルネックの移動**（分解 → 実行リソース）が重要観察として明示
- **Q25**: Q5 の著者見解と接続、停滞要因に「人間にしかできないアクションの実行リソース不足」を追加。「ボトルネックの移動」観点も統合
- **[concepts/有限化と無限ネットワーク.md](concepts/有限化と無限ネットワーク.md)**: 接続装置進化の表に「2026-05-07 著者見解の更新」節を追加、A 不要・サービス提供論の位置づけを明示
- **[entities/NISHIOアシスタント.md](entities/NISHIOアシスタント.md)**: 「著者の最新見解」節を追加、2024 年期の記録 + 第三者向け窓口として保存し続ける旨を明記
- 設計判断: 著者の生コメント（raw）と、AI による合成知（wiki）の **両方を保持**。raw は「あの時こう言った」の記録、wiki は「現時点でどう整理されているか」の合成
- 含意: 「[Q26](questions/未解決の問い.md)（人間割り込みコメントの扱い）」への一つの解：**人間が raw に書く → AI が ingest → wiki に AI 合成知として反映** という処理サイクルが今回機能した実例

## [2026-05-07] retraction + cleanup | `nishio:` コメントを raw に移して Wiki を AI テキストのみに復元

著者の追加指示「`nishio:` コメントは raw に移し、Wiki は AI が書いたテキストだけの状態に戻せ」を反映：

- 取り消し: [CLAUDE.md](../CLAUDE.md) から「`nishio:` プレフィックス慣習」節を削除（schema 化撤回）
- **移動**: 著者の Q4・Q5 直筆コメントを `raw/2026-05-07-nishio-Q4Q5コメント.txt` に保存（元の挿入位置と文脈付き）
- **削除**: [questions/未解決の問い.md](questions/未解決の問い.md) から `nishio:` 行 2 件を削除し、Wiki を AI 生成テキストのみの状態に復元
- 真の問題は **AI が同一ファイルを編集中に人間がコメントを書きたくなったときどうするか**。これを未解決の問いとして格上げ（→ [Q26](questions/未解決の問い.md)）
- 含意: Wiki と raw の役割分担（CLAUDE.md の 3 層アーキテクチャ）が再確認された。**人間の生コメントは raw、wiki は AI による合成知** という原則を逸脱しない
- 次のセッションで raw → wiki への正規 ingest を行うかは別途判断（Q4・Q5 の substantive 更新候補）

## [2026-05-07] query | Day 15 — Q1 サブトピック「記憶」「やる気」の再フレーミング

- 著者が Q1 で挙げていた書き切れない論点「やる気」「記憶」について、素朴な枠組み自体が LLM 時代に不適切であることを言語化
- 新規ページ:
  - [concepts/想起の設計.md](concepts/想起の設計.md) — 「記憶」を保存と想起に分け、想起側に焦点。LENCHI 第二部の主要概念群を横断する整理
  - [timeline/Day15.md](timeline/Day15.md) — 本セッション
- 更新:
  - [questions/未解決の問い.md](questions/未解決の問い.md) Q1 — 再フレーミングへの参照に書き換え、Q24（記憶=想起の設計）と Q25（プロジェクトが進まない問題）を新設
  - [index.md](index.md) — 想起の設計、Day 15 を登録、active 件数を 22 に更新
- 重要な発見:
  - **本書はすでに「想起の設計」を扱っていた** — 後段としてのWiki / 段階的開示 / ナラティブの価値 / Naive RAG 反省 / フラクタル要約 / 思考の熟成 / コンテキスト維持 はすべて想起設計の各側面
  - 「やる気」概念の解体: 心理資源メタファーが原因（目的不明確 / 道筋不可視 / 認知負荷集中 / 進捗不可視）を隠す。遂行主体は人間とは限らない時代の一般化が必要
- 設計判断:
  - サブトピック再フレーミングは Q24/Q25 として独立化（Q1 内のかっこ書きから昇格）。第一章 / 前書きの章ドラフト見直しの引き金になる
  - 想起の設計を独立概念ページに（既存概念群を束ねるメタ概念として）

## [2026-05-06] schema | 解決済みの問いを別ファイルに分離

- 著者の指摘: 解決したものは解決日時とセットで別のページに移動すべき
- 新規 [questions/解決済みの問い.md](questions/解決済みの問い.md) を作成、Q14・Q16・Q17 を解決日付き（いずれも 2026-05-02）で移動
- [questions/未解決の問い.md](questions/未解決の問い.md) からは Q14・Q16・Q17 を削除（Q 番号は安定識別子なので欠番のまま保持）
- [questions/未解決の問い.md](questions/未解決の問い.md) 冒頭に「アクティブ vs アーカイブの分離」節を追加
- [CLAUDE.md](../CLAUDE.md) のスキーマ記述に分離方針を追記、ディレクトリレイアウトの注記も更新
- [index.md](index.md) で両ファイルを並列に登録、active 件数を 20 に更新
- 設計判断:
  - **部分対応・半解決はアクティブ側に残す**（Q11/Q12/Q20 など、残課題があるため）
  - **Q 番号は両ファイルにまたがって一意**。アーカイブによる欠番は OK（履歴の残し方として番号の連続性より「解決日付きで保存」を優先）
  - Q を「いつ解決したか」が時間軸で navigable になることで、second-class artifact だった解決事例が first-class に昇格

## [2026-05-04] query | Day 14 — 3-Wiki 比較実験と自己観察の fill back

- 著者が同じ問いを 3 Wiki（Karpathy LLM Wiki / ConnectingDots / LENCHI）に並列照会し、差分を 5 観点で分析
- LENCHI Wiki 側で A3 の特徴づけを **自己修正**: 「ingest が新概念ではなく未決 Q 追加として記録される」は不正確 → 正確には「**新概念追加 + 未決 Q 層の状態変化として二重に記録される**」
- 新規ページ:
  - [concepts/Wikiの人格化.md](concepts/Wikiの人格化.md) — wikis-as-personas、手動 orchestrator パターン、5 つの差分観察
  - [timeline/Day14.md](timeline/Day14.md) — 本セッション
- 軽微な更新:
  - [questions/未解決の問い.md](questions/未解決の問い.md) — 冒頭にファイル自体の位置づけ（first-class artifact、二層記録の question layer）を明示
  - [index.md](index.md) — Wikiの人格化、Day 14 を登録
- 設計判断:
  - A3 の特徴づけ修正を Day 14 timeline に記録（自己観察を一級の知的資産として扱う）
  - Wikiの人格化 を独立概念ページに（LENCHI 主題と他 Wiki との対比から、本書全体の理論枠を補強する位置づけ）

## [2026-05-03] ingest | Day 13 — MindTrellis / ConnectingDots / Kozaneba 三者対比

- Source: `raw/2026-05-03-mindtrellis-connectingdots-GPT.txt`（西尾 × ChatGPT GPT-5系の4ラウンド対話、973行）
- 当初 `wiki/concepts/gpt-mindtrellis-connectingdots-20260503.md` として誤配置されていた → `raw/` に改名移動（生対話ログは raw の領分）
- 新規ページ:
  - [timeline/Day13.md](timeline/Day13.md) — 三者対比と5週間アクションプランの記録
  - [concepts/ConnectingDots.md](concepts/ConnectingDots.md) — 西尾自身の並走設計システム。**事実・関係・解釈・物語・表示の4層分離**（Dots/Relations/Stories/Views）。LENCHI Wiki と「同じ問題への別アプローチ」
  - [entities/MindTrellis.md](entities/MindTrellis.md) — 2026年研究システム（arXiv:2604.23129）。AI と人間が同じ知識グラフを共同編集。「AI 生成構造を暫定物として扱う」設計思想
- 軽微な更新:
  - [entities/Kozaneba.md](entities/Kozaneba.md) — 隣接システム MindTrellis / ConnectingDots との関係節を追加。Kozaneba は ConnectingDots の View の一種、独自性は「前言語的な構造化」
  - [concepts/ナラティブの価値.md](concepts/ナラティブの価値.md) — ConnectingDots を「6軸損失問題への別アプローチ」として明示。LENCHI は raw/wiki 二層、ConnectingDots は Story 層で対応
  - [questions/未解決の問い.md](questions/未解決の問い.md) — Q19 に MindTrellis を追加、Q23（ConnectingDots プロジェクトと LENCHI Wiki の連動）を新設
  - [index.md](index.md) — 新概念1件、新エンティティ1件、Day 13、新 raw ファイルを登録、外部研究カテゴリを新設、問い数を 23 に更新
- 設計判断:
  - **MindTrellis をエンティティ化**: 特定の研究システムでありエンティティページが妥当（[Q19](questions/未解決の問い.md) で挙げた他の研究 RAG / ReAct / MemGPT 等は概念ページ内の言及のみだが、MindTrellis は LENCHI と接続点が深い）
  - **ConnectingDots を概念ページに**: 西尾の設計思想であり実装はこれから。エンティティ（実体）ではなく設計パターン
  - **5週間アクションプラン自体は ingest しない**: LENCHI 側で週次追跡するかは [Q23](questions/未解決の問い.md) で著者と要否を判断

## [2026-05-03] lint | Day 12 後の Wiki 健康診断と前向き整備

実施項目: 孤児ページ、古い主張、欠落概念、章ドラフトの「次にやるべきこと」鮮度、未解決の問い更新状況。

### 発見

- **A. 孤児ページなし** — 全 19 概念・14 エンティティが最低 4 件の incoming reference。
- **B. 古い主張**: index.md の現行モデル分類で 2024/2026 区分が弱い。発散と収束.md の「課題」節が時系列読みにくい。KJ法とLLM.md の GPT-4o 観察は 2024 年のままで Q10 関連。第二章.md の Naive RAG 構想が Day 12 Session B/C の Modern RAG への構造変化を反映していない。
- **C. 欠落概念**: **Claude Code** が頻出するが独立エンティティページなし。Plurality / ブロードキャスティングは独立化不要（既存集約で十分）。
- **D. 章ドラフト鮮度**: 前書き・第一章・第二章の「残課題」が Day 12 進展を反映していない。第二部 導入章の見取り図は更新済み。
- **E. 未解決の問い**: 最新（直近で Q14/16/17 解決、Q15/19/20/21/22 新設、Q3/Q4 に LLM Wiki 追加）。

### 実施した整備

1. 新規 [entities/ClaudeCode.md](entities/ClaudeCode.md) — Skills / CLAUDE.md / auto memory / memory tool / filesystem access を時系列で整理、LLM Wiki の先行的実装として位置づけ、NISHIOアシスタントとの対比、関連概念へのリンク。
2. [index.md](index.md) — 2024 期モデル群に「歴史記録として保存」注記、2026 現行モデルを「第二部以降の主役」に改名、新カテゴリ「エージェント基盤」を追加し Claude Code を登録。
3. [chapters/第二章.md](chapters/第二章.md) — 残課題冒頭に「構造的な再考が必要」の Lint 注記を追加、節 3 を NISHIO アシスタント＋Claude Code + Wiki の二段構成に書き換え、節 5 に [後段としてのWiki](concepts/後段としてのWiki.md)・[段階的開示](concepts/段階的開示.md) を追記。
4. [chapters/前書き.md](chapters/前書き.md) と [chapters/第一章.md](chapters/第一章.md) — 残課題に Day 12 進展への接続項目（[Q13](questions/未解決の問い.md) / [Q15](questions/未解決の問い.md)）を追加。
5. [concepts/発散と収束.md](concepts/発散と収束.md) — 「何が課題か」節を 2024 年期の観察として明示し、5 候補をそれぞれ年代タグ付きに整理。
6. 本 Lint 結果を log.md に記録（このエントリ）。

### 設計判断

- 2024 年期の章ドラフト本文（前書き・第一章・第二章の本文部）は **書誌的事実として保存** し更新しない。残課題セクションのみ Lint 注記を追加。
- Plurality は独立エンティティ化しない。本書主題から外れるため [デジタル民主主義](entities/デジタル民主主義.md) と [ブロードリスニング](concepts/ブロードリスニング.md) 内の集約で十分。

## [2026-05-02] query | NISHIO アシスタントと Claude Code + LLM Wiki を「同じ機能の別実装」として位置づけ

- 著者の指摘: 「NISHIO アシスタントの『特化した記憶を持って話し相手になる』性質も、LLM Wiki とセットになった Claude Code によって実現されている」
- 整理: 両者は **同じ機能の別実装**。NISHIO アシスタントは **Naive RAG 型**、Claude Code + LLM Wiki は **段階的開示型**。これは Day 12 Session B の「Naive RAG → Modern RAG」構造変化が個人知識アシスタントにも当てはまる構図
- 更新:
  - [questions/未解決の問い.md](questions/未解決の問い.md) Q4 — 中間層の 2 選択肢（A: NISHIO アシスタント、B: Claude Code + LLM Wiki）を明示
  - [entities/NISHIOアシスタント.md](entities/NISHIOアシスタント.md) — 別実装としての Claude Code + LLM Wiki を比較表で対比、発散用の窓口としての継続価値と、著者自身の知的生産パートナーとしての主役交代を整理
  - [concepts/有限化と無限ネットワーク.md](concepts/有限化と無限ネットワーク.md) — 「接続装置の進化」節を追加。2024 年 vs 2026 年の中間層を比較

## [2026-05-02] query | LLM Wiki を Q3（収束支援）の第 4 候補として位置づけ

- 著者の指摘: 「この収束支援は現状 LLM Wiki がとても有望」
- [Q3](questions/未解決の問い.md) の解候補に LLM Wiki を **第 4 候補（現状もっとも有望）** として追加
- [concepts/発散と収束.md](concepts/発散と収束.md) に「LLM Wiki による収束支援」節を新設。三段構えで整理：
  1. 概念抽出そのものが収束操作
  2. 段階的開示で overview ↔ 詳細の往復
  3. 後段としての Wiki が並列発散を時間をかけて吸収・収束
- 従来の 4 候補（コンテキスト幅／フラクタル要約／KJ法／Kozaneba）との関係を「Wiki がそれらを **束ねるメタ装置**」として整理
- [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) の見取り図に「収束支援装置としての LLM Wiki」節を追加候補として登録

## [2026-05-02] ingest | Day 12 Session C — Q14・Q17 解決、ナラティブの価値 言語化

- Sources: 3 ファイル
  - `raw/nishio-激動の2024年5月下旬.1hop.txt`（27ページ）— Q14 補強
  - `raw/blu3mo-fractal_reader.2hop.txt`（10ページ）— Q17 補強
  - `raw/nishio-直線的でない時間.1hop.txt`（10ページ）— 思考の熟成 補強、ナラティブの価値 発見
- Q14 を **解決**: ブロードリスニング本そのもののプロセスログは混ぜない、付随 Wiki と「情報処理」誌寄稿は参照対象
- Q17 を **解決**: Fractal Reader システム実体・コスト構造・派生構想（非対称なエディタ）を反映
- 新規ページ:
  - [concepts/ナラティブの価値.md](concepts/ナラティブの価値.md) — wiki化で失われる6次元（暗黙知／順序／動機／記憶／共感／意味の生成）。**LENCHI の `raw/` + `wiki/` 二層分離設計の理論的根拠** として位置づけた
  - [concepts/ブロードリスニング.md](concepts/ブロードリスニング.md) — 集団における知的生産性向上。LENCHI 主題の集団版
  - [entities/ブロードリスニング本.md](entities/ブロードリスニング本.md) — 並走中の別書籍プロジェクト（2026-09 出版予定）
  - [timeline/Day12.md](timeline/Day12.md) Session C — 本セッションの記録
- 大幅更新:
  - [concepts/フラクタル要約.md](concepts/フラクタル要約.md) — Fractal Reader 実体・アルゴリズム・コスト・派生構想（非対称なエディタ）
  - [entities/青山柊太朗.md](entities/青山柊太朗.md) — Fractal Reader 運営の「経営者は意思決定が仕事」体験的気づき、ブロードリスニング本への共著関与
  - [entities/デジタル民主主義.md](entities/デジタル民主主義.md) — 中断動機の詳細タイムライン（2024-05-13〜2024-07-25）
  - [entities/西尾泰和.md](entities/西尾泰和.md) — システム理解力の系譜に「集団スケール」（階層組織 2018 → 個人情報とマネタイズ 2019 → LLMがもたらす組織構造の変化 2023 → ブロードリスニング 2024）を追加
  - [concepts/思考の熟成.md](concepts/思考の熟成.md) — ジェンドリン哲学のシータ図、主体客体交換、ストーリーの交差点で機構を補強
- 軽微な更新:
  - [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) — 見取り図に「ナラティブの価値と二層分離」節を追加
  - [questions/未解決の問い.md](questions/未解決の問い.md) — Q14・Q17 を解決に格下げ、Q21（個人/集団の知的生産の橋渡し）と Q22（ブロードリスニング本付随 Wiki の比較取り込み）を新設
  - [index.md](index.md) — 新概念2件、新エンティティ1件、Day 12 Session C、新 raw 3ファイルを登録、問い数を 22 に更新
- 重要な発見: **ナラティブの価値の 6 次元整理が、LENCHI の `raw/` 改変禁止原則の事後的根拠を提供する**。これは Karpathy の LLM Wiki への重要な批評的補足として第二部本論で扱う価値がある（→ [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) に節を予約）
- 設計判断:
  - 「ストーリーの交差点がアトムになる」は独立ページにせず [思考の熟成](concepts/思考の熟成.md) の機構補強として記述（同一の機構に対する別表現と判断）
  - 安野貴博、関治之、Audrey Tang、tokoroten 等の人物は独立エンティティページにせず [デジタル民主主義](entities/デジタル民主主義.md) と [ブロードリスニング](concepts/ブロードリスニング.md) のタイムライン内で言及（LENCHI の主題と直接関係しないため）

## [2026-05-02] ingest | Day 12 Session B — Q16 検証（GPT 5.5 Pro サーベイ）

- Source: `raw/2026-05-02-Q16検証-GPT.txt`（西尾 × ChatGPT GPT-5系の3ラウンド対話、当初 `a.txt` として置かれ後に改名）
- 動機: [Day 12](timeline/Day12.md) で残した [Q16](questions/未解決の問い.md)（Karpathy LLM Wiki の歴史的位置づけ検証）への回答が得られた
- Q16 を **解決（概ね妥当・条件付き）** に格下げ
- 新規ページ:
  - [timeline/Day12.md](timeline/Day12.md) Session B — Q16 検証セッションの記録
  - [concepts/段階的開示.md](concepts/段階的開示.md) — Progressive Disclosure。Nielsen / Shneiderman の HCI 原理から Skills、LLM Wiki までの系譜を整理。本書の中心概念に格上げ
- 大幅更新:
  - [concepts/RAG.md](concepts/RAG.md) — Naive RAG とそのバックラッシュ、Advanced/Modular RAG、Contextual Retrieval、LLM Wiki / Claude Code との関係を新節として追加
  - [concepts/コンテキスト維持.md](concepts/コンテキスト維持.md) — Karpathy 帰属節を Day 12 Session B 検証済みの精密版に置き換え（API memory tool / Skills / auto memory の時系列訂正を含む）
  - [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) — 「Karpathy 帰属の補正」節を検証済みの内容に差し替え。本論見取り図に「段階的開示と外部記憶の系譜」節を追加
- 軽微な更新:
  - [concepts/フラクタル要約.md](concepts/フラクタル要約.md) — 段階的開示への接続を関連概念に追加
  - [questions/未解決の問い.md](questions/未解決の問い.md) — Q16 を解決に格下げ、Q19（外部記憶研究系譜の本文組み込み）と Q20（raw ファイル命名規約）を新設
  - [index.md](index.md) — 段階的開示、Day 12 Session B、新 raw ファイルを登録、問い数を 20 に更新
- 設計判断:
  - 「filesystem access の進歩がソースコード領域から需要を生んだ」という著者の重要観察は、独立ページではなく [段階的開示](concepts/段階的開示.md) 内の一節として記録（系譜の枝として位置づくため）
  - 研究文献（A-MEM、Lost in the Middle、Contextual Retrieval 等）は Wiki に名前だけ記録し、各論文の本格的読解は別 ingest として Q19 に登録

## [2026-05-02] ingest | 青山柊太朗（blu3mo）のプロフィール、フラクタル要約帰属の正確化

- Source: `raw/blu3mo-自分について2024.1hop.txt`（Scrapbox `自分について2024` 中心の1-hopエクスポート、15ページ）
- 動機: 直前の Day 12 ingest で著者は [フラクタル要約](concepts/フラクタル要約.md) のオリジネーターを「青山君」と言及。エージェントが下の名前を「諒」と推測して記載したのは誤り。本資料により **青山柊太朗（あおやま しゅうたろう / blu3mo / Bluemo）** であると確定。
- 新規ページ: [entities/青山柊太朗.md](entities/青山柊太朗.md) — Columbia大CS+哲学副専攻、孫正義育英財団1期、IPA未踏2020、柳井正財団6期生、国立情報学研究所「情報科学の達人」1期。研究テーマ "Asymmetric Reality"。情報科学の達人時代に Saliencyを用いた授業映像要約の研究を行っており、フラクタル要約の系譜が確認できる。
- 修正:
  - [concepts/フラクタル要約.md](concepts/フラクタル要約.md) — 「青山（諒）」を「青山柊太朗（blu3mo）」に修正、エンティティへリンク、研究系譜（Saliency要約→フラクタル要約）を追記
  - [timeline/Day12.md](timeline/Day12.md) — 同様に修正（2か所）
  - [questions/未解決の問い.md](questions/未解決の問い.md) Q17 — 同様に修正、青山の Scrapbox を入口とする取り込み手順を補足
  - [index.md](index.md) — 人物に青山柊太朗を追加、raw 資料に新ファイルを登録
- 設計判断: 青山の研究テーマ全体（Asymmetric Reality / Kineto / asym-chat / 弾性同期）は LENCHI の主題と思想的に隣接するが、本書プロジェクトに直接素材として取り込むものではないため、エンティティページ内の「LENCHIと思想的に交差する点」節で接続点だけ明示する形に留めた。

## [2026-05-02] ingest | Day 12 — Wiki初読・並列実行・概念の再定義

- Source: `raw/2026-05-02.txt`（著者が Wiki を新幹線で初通読しながら書いたメモ）
- 新規ページ:
  - [timeline/Day12.md](timeline/Day12.md)
  - [concepts/後段としてのWiki.md](concepts/後段としてのWiki.md) — Wikiを下流に置くことで上流の探索が並列化される
  - [concepts/思考の熟成.md](concepts/思考の熟成.md) — 「放置」ではなく異経路で同じ場所に辿り着くことが熟成の機構
- 更新ページ:
  - [concepts/フラクタル要約.md](concepts/フラクタル要約.md) — 青山（当初「諒」と誤記、後の ingest で **青山柊太朗 / blu3mo** と訂正）のアイデアであるという出典追加。一般AI要約との対比考察を取り込み候補に
  - [concepts/コンテキスト維持.md](concepts/コンテキスト維持.md) — Karpathyの位置づけを「単発発明」から「漸進的有用化の言語化」に補正、Claude Code Skills が早期形態という補助仮説を追加、後段としてのWikiへの接続
  - [concepts/LLM時代の知的生産.md](concepts/LLM時代の知的生産.md) — 「人間×AI協働」前提を明示し、AI単独完結時代に「趣味としての知的生産本」が残る可能性を追加
  - [concepts/創発的アプローチ.md](concepts/創発的アプローチ.md) — 思考の熟成へのリンク追加
  - [entities/デジタル民主主義.md](entities/デジタル民主主義.md) — 中断動機の補足（ブロードリスニング＝集団の知的生産性向上）
  - [entities/西尾泰和.md](entities/西尾泰和.md) — システム理解力の系譜（プログラム挙動→言語→言語史→知的生産→LLM時代）
  - [chapters/第二部-LLM_Wikiの導入.md](chapters/第二部-LLM_Wikiの導入.md) — 「後段としてのWiki」節と「Karpathy帰属の補正」節を追加
  - [overview.md](overview.md) — 「プロジェクトの性格」節を新設（書籍プロジェクトという呼称の不正確さの明示、改訂版10年後の想定）
  - [questions/未解決の問い.md](questions/未解決の問い.md) — Q14を「部分再開」に格上げ（情報処理原稿の取り込み候補化）。Q15（人間×AI前提の妥当性）、Q16（Karpathyの歴史的位置づけ検証）、Q17（青山のフラクタル要約考察取り込み）、Q18（後段としてのWikiの実例化）を新設
  - [index.md](index.md) — 新概念2件、Day 12、新raw資料を登録
- 設計判断: 著者の「概念ページが面白い／他人の視線での整理」観察は独立ページ化せず、Day 12 のキー観察として記録（Wiki読書の固有価値の論点だが、概念として取り出すには未成熟）

## [2026-05-01] ingest | 現行 LLM 動向（Q12 部分対応）

利用者判断: Q14（デジタル民主主義書籍 ingest）は **不採用**で記録。Q12（後発モデル追従）に着手。

- WebSearch で 2026-05 時点の状況を確認。Claude 4 世代の Opus 4.7（2026-04-16）・Sonnet 4.6・GPT-5 世代の 5.5（2026-04-23）が現行フロンティア。
- 新設: [entities/Claude4系.md](entities/Claude4系.md)、[entities/GPT-5系.md](entities/GPT-5系.md)。
- 更新: [index.md](index.md) に現行モデル節を追加、[questions/未解決の問い.md](questions/未解決の問い.md) Q12 を **部分対応済み** に格下げ、Q14 を **解決: 採用しない** で記録。
- 設計判断: 既存 [entities/Claude3Opus.md](entities/Claude3Opus.md) 等は **2024 期の記録として保存**し、現行は別エンティティに分離。これにより各時点での LLM 状態が比較可能になる。

## [2026-05-01] lint | Day 11 後の整合性チェック

新方針（LLM Wiki 導入・第二部開始）を受けて既存ページを点検した。

- **A** 古い "as-of" の明示: [entities/Claude3Opus.md](entities/Claude3Opus.md)、[entities/o1pro.md](entities/o1pro.md)、[entities/ChatGPT.md](entities/ChatGPT.md) に「これは2024年期の記録」である旨を追加し、Q12 にリンク。
- **B** [concepts/コンテキスト維持.md](concepts/コンテキスト維持.md) に「構造解 — LLM Wiki の導入」節を追加。Day 11 と 第二部 導入章へ接続。
- **C** [questions/未解決の問い.md](questions/未解決の問い.md) を更新: Q6 に第二部の venue 確定を追記、Q11 を **半解決** に格下げ、Q12 を **優先度高** に格上げして17か月空白を反映、Q13（第一部・第二部の接続）と Q14（デジタル民主主義書籍 ingest）を新設。
- **D** [CLAUDE.md](../CLAUDE.md) に `questions/*.md` テンプレートを追加。
- 孤児ページ無し。書誌的事実として保存すべき2024年の章本文（前書き・第一章）は更新せず原文保存。

## [2026-05-01] ingest | Day 11 — プロジェクト再起動・第二部開始

- 利用者からの状況更新: デジタル民主主義活動が一段落、関連書籍を 2026-09 出版予定。LENCHI 再起動。
- 「Karpathy の LLM Wiki を導入したことの解説」が本日のアクション。
- 作成: `wiki/timeline/Day11.md`、`wiki/chapters/第二部-LLM_Wikiの導入.md`（初稿40%）
- 更新: `wiki/overview.md`（再起動ステータス・第二部追加）、`wiki/index.md`（Day11・第二部）、`wiki/entities/デジタル民主主義.md`（活動一段落・出版予定）、`CLAUDE.md`（LLM Wiki の帰属を Karpathy に修正）
- 次の推奨: [第二部 導入章](chapters/第二部-LLM_Wikiの導入.md) 末尾の「第二部で書くこと」見取り図に従い、次節（記憶の3層構造）を着手

## [2026-05-01] ingest | Wiki初期構築

- Source: `raw/nishio-llmを使いこなすエンジニアの知的生産術.2hop.txt`（Scrapbox エクスポート、133ページ）
- 対象期間: 2024-04-08（Day1）〜 2024-12-08（Day10）
- 作成したページ:
  - スキーマ: `CLAUDE.md`
  - ハブ: `wiki/overview.md`、`wiki/index.md`、`wiki/log.md`
  - 章ドラフト 4: `wiki/chapters/{前書き,第一章,第二章,講演}.md`
  - 概念 14: `wiki/concepts/*.md`
  - エンティティ 10: `wiki/entities/*.md`
  - タイムライン 9: `wiki/timeline/{Day1〜Day4, Day6〜Day10}.md`（Day 5は記録なし）
  - 未解決の問い 1: `wiki/questions/未解決の問い.md`
- 参照モデル: [llm-wiki.md](../llm-wiki.md) のパターンを採用
- 次の推奨アクション: `questions/未解決の問い.md` の Q6（実践編の新章執筆）から着手
