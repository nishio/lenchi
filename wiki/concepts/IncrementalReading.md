# Incremental Reading / Writing

[Piotr Wozniak](../entities/PiotrWozniak.md) が SuperMemo 上で実装した、**読む・捨てる・抜き出す・覚える・保留する**を同じ流れに入れる手法。電子テキストを一気に読むのではなく、記事・本・抜粋・カードを **優先度付きで少しずつ処理し**、重要部分を Extract / Cloze / Q&A へ変換し、間隔反復で長期記憶に載せる（**Incremental Reading, IR**）。逆方向の合成プロセスが **Incremental Writing, IW** で、断片的アイデアを優先度付きで再訪しながら文章構造へ合成する。

## 来歴

- 1993年: ハイパーテキスト連携構想
- 1999年: Wozniak が IR を構想、reading list 機能
- 2000年3月27日: SuperMemo for Windows に IR 実装（公式の「IR の誕生日」）
- 西尾泰和は [前著 Ch4](../entities/エンジニアの知的生産術2018.md)（[復習のための教材を作る](復習のための教材を作る.md) p.139〜140）で IR を保留点付きで紹介
- LENCHI [Q27](../questions/未解決の問い.md) ingest 待ち #2 として 2026-05-08 取得（`raw/2026-05-08-incremental-reading-GPT.txt`）

## Incremental Reading の芯

従来の読書は「**読み切るか、積むか、忘れるか**」になりがち。IR では各断片に **優先度・復習予定・文脈・派生カード** を持たせる。

### 最小ワークフロー

1. 電子記事・本・PDF・Webページを SuperMemo にインポート
2. 重要そうな断片を Extract（Alt+X）
3. 覚える価値がある短文を Cloze 化（Alt+Z）
4. 断片・記事・カードに優先度
5. 重要なものから再訪、不要は dismiss・低優先度化
6. 繰り返しの過程で、理解が追いついた断片だけを深く処理

### 設計の本質

- **未処理のまま残すこと自体が失敗ではない** — 低優先度を後回しにできることが情報過多への対処
- **価値の低いものは明示的決定なしにフェードアウト** — 提示間隔が広がっていく
- **Priority queue** — 既存知識の保持と新規読書欲求の衝突を扱う仕組み
- **読書速度は知識処理速度に従う** — 速さそのものではなく「知識の流入」を最適化する。今日 skim したものを後で戻すことで、見落とし不安を減らす

## Incremental Writing の芯

書く作業を **一回の線形な集中ではなく、断片の発生・再訪・再配置・統合**として扱う。全体像を頭の中だけに保持せず、SuperMemo の collection / knowledge tree に外在化する。

### 構造

- **ARTICLE ブランチ** — 文章の仮構造
- **TO DO ブランチ** — 未処理素材
- 両方を優先度付きで少しずつ再訪
- その時点で扱う価値のある断片だけを書き換え・移動・統合
- 期限が近づいたら ARTICLE を export して線形文書に

非予測的に交差しながら進むことで、論理構造の発達・矛盾の除去・重複統合に役立つ。

## LENCHI 側での更新（[Q27](../questions/未解決の問い.md) Q-tracking 再設計の参照点）

LENCHI の現行 `questions/未解決の問い.md` ／ `questions/解決済みの問い.md` という **active/archive 二分法** は、IR 系の **priority queue + 復習間隔** に再設計する候補（[Q27](../questions/未解決の問い.md)）。直接マッピング：

| 現行 LENCHI | IR モデル |
|---|---|
| Q (未解決の問い) | 断片 / カード |
| 「未解決」/「解決済み」二分法 | 優先度 + 提示間隔 |
| 著者がコメントすると更新 | review すると間隔がリセット |
| 解決後アーカイブ | 価値の低いものは間隔が広がりフェードアウト |
| 概念ページ化 | Extract / Cloze 相当 |

LENCHI の `wiki/chapters/` + `wiki/questions/` + `wiki/concepts/` の三層構造は、IW の **ARTICLE / TO DO / 中間素材** にほぼ写像できる：

- chapters/ = ARTICLE ブランチ（線形文書化目標）
- questions/未解決の問い.md = TO DO ブランチ（未処理）
- concepts/ + entities/ = 中間素材（断片を概念単位で統合した状態）

## 西尾泰和の保留点（前著 Ch4 で明示）

[前著 (2018)](../entities/エンジニアの知的生産術2018.md) p.139〜140 で著者は IR を「とても有望だがまだ発展途上」と評価した上で、次の保留点を明示：

1. **十分濃縮されたメモに何をすればよいかわからない** — IR が濃縮の過程は扱うが、濃縮しきった後の運用が不明
2. **Wozniak の「穴埋め問題に変換する」アプローチにしっくりこない** — 本によって読み方が変わるはずで、画一的な変換は不適当

これらは **LLM 時代に再検討する余地のある未解決問題** であり、LENCHI の問いに昇格できる：
- 保留点1 → LLM が「濃縮済みメモから新しい問いを生成する」ことで持続可能化
- 保留点2 → 穴埋め変換でなく、LLM が **文脈に応じた多様な問い** を動的生成する形なら西尾の懸念に応える

## 落とし穴

- **学習曲線とツール習熟コスト** — 特に IW は IR に熟達した人向け
- **大きな知識データベースが育つまで利点が見えにくい** — 初期段階では価値実感が困難
- **デジタル前提とツール依存** — SuperMemo の独自実装に拘束される
- **誤用による時間浪費** — 「集めて Extract するだけ」で満足する罠

## 批判的に読むべき点

Wozniak の文章は方法の発明者・実践者による一次情報として価値があるが、保持率・速度・創造性向上などの主張は **SuperMemo の内部測定や本人の長期実践に基づく** ものが多く、第三者による厳密な比較実験ではない。Michael Nielsen も Anki 経験談について「自分は記憶科学の専門家ではなく個人的観察と非公式ルールの集積」と注記している（"Augmenting Long-term Memory" 2018）。

## 近縁実装

- **Anki + tvhong/incremental-reading** add-on — bare-bones。SuperMemo の minimum definition には達していない
- **mir.el** (Emacs) — import / priority / extract / dismiss / review はあるが cloze deletion なし
- **org-drill** (Org-mode) — Web 断片を capture し cloze で drill 化
- **Michael Nielsen の Anki 実践** — Wozniak が「Nielsen は IR を独立に再発見した」と論じる

## 関連概念

- [復習のための教材を作る](復習のための教材を作る.md) — 西尾の前著 Ch4 における IR 紹介
- [想起の設計](想起の設計.md) — IR は想起設計の優先度づけ方法
- [常緑のノート](常緑のノート.md) — Matuschak は IR / Spaced Repetition と親和的
- [後段としてのWiki](後段としてのWiki.md) — IR の priority queue + フェードアウト機構は「下流に永続記憶を置く」設計と整合
- [思考の熟成](思考の熟成.md) — 「複数情報源からの情報がランダムな順番で提示されることで知識との結合が促進」は熟成の機構
- [Q27（Q-tracking 再設計）](../questions/未解決の問い.md) — 本概念が直接の参照点

## 出典

- raw: `raw/2026-05-08-incremental-reading-GPT.txt`（2026-05-08 ingest）
- 一次資料: supermemo.guru, super-memory.com（[PiotrWozniak](../entities/PiotrWozniak.md) 参照）
- Michael Nielsen "Augmenting Long-term Memory"（augmentingcognition.com）
