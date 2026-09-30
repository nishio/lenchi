# Kozaneba

[西尾泰和](西尾泰和.md) が開発した **デジタル文房具**。紙の [KJ法](../concepts/KJ法とLLM.md) を電子化したもの。線引き、ズーム、コピー・バックアップ機能を持ち、アイデアの空間配置・グループ化・関連付けに使う。

## LENCHI でのこの本の位置づけ

- [第二章](../chapters/第二章.md) のもうひとつの主役。「紙の KJ法 → Kozaneba」という著者の道具の進化を語る軸。
- 本プロジェクトでは Day1〜Day7 で講演資料の構造化に活用（[Day7](../timeline/Day7.md) は特に Kozaneba 中心）。
- 著者は LLM の出力（テキスト断片）を Kozaneba に流し込み、空間配置で構造化する運用を実験している。

## 既知の限界

- マインドマップの解像度を [GPT-4o](ChatGPT.md) で読み取らせる試みは成功していない。視覚的構造を LLM に渡すワークフローは未解決（[KJ法とLLM](../concepts/KJ法とLLM.md)）→ Day 16（2026-05-08）で画像経由をやめ JSON で渡す方針へ（下の「LLM 受け渡しの新方針」節）。

## 隣接システムとの関係（[Day 13](../timeline/Day13.md) 追記）

2026 年に隣接する 2 つのシステムが浮上した：

- **[MindTrellis](MindTrellis.md)**（外部研究、arXiv:2604.23129）— AI と人間が同じ知識グラフを共同編集。意味関係を明示することに強い
- **[ConnectingDots](../concepts/ConnectingDots.md)**（西尾自身の設計）— 事実・関係・解釈・物語・表示の 4 層分離。Kozaneba は **その View の一種** として位置づけ可能

GPT による三者の整理：

> ConnectingDots = データモデル / 思想 / 事実と解釈の分離
> MindTrellis = 文書から Dots と Relations を育てる AI 機構
> Kozaneba = Dots, Relations, Stories を触る空間 UI

Kozaneba の独自性は「**前言語的な構造化**」に強い点。MindTrellis の知識グラフは「意味関係」を明示したがるが、KJ法的な配置は「**[まだ言語化できない近さ](../concepts/まだ言語化できない近さ.md)**」も扱える（[Day 16](../timeline/Day16.md) で独立概念ページ化）。ConnectingDots の 5 週間アクションプラン（[Day 13](../timeline/Day13.md)）では、Kozaneba は第 4 週で **Story 編集の作業 View** として接続予定。

## LLM 受け渡しの新方針（[Day 16](../timeline/Day16.md)、[Q10](../questions/未解決の問い.md)）

著者の方針更新：画像経由ではなく **JSON エクスポート + Claude Code + 視線エミュレーションスクリプト** で LLM に読ませる。具体には大きいこざねから順に注視 → 隣接近接 → リンク追跡、というスクリプトで人間の読み方を再現する。距離計算は LLM ではなくスクリプトで行う方が向いているという判断。これは「[まだ言語化できない近さ](../concepts/まだ言語化できない近さ.md)」を LLM に伝えるプロトコル設計でもある。

## 道具の世代交代（[Day 16](../timeline/Day16.md)、[Q6](../questions/未解決の問い.md)/[Q7](../questions/未解決の問い.md)）

著者見解：現時点の Kozaneba は **LLM がここまで成長する以前に作られたサービス** であり、基本的には新しいものが作られるべき。本書（特に [第二章](../chapters/第二章.md)）での Kozaneba 言及は「**当時こう運用していた**」という歴史記録の側面を持つ。Kozaneba の独自ニッチ「[まだ言語化できない近さ](../concepts/まだ言語化できない近さ.md)」は LLM 時代でも残る価値として再評価できる。→ 2026-05-16 には、現行 Kozaneba の改造と新規開発を並行する方針が選ばれた（kozaneba-dev-ai の wiki）。

## 出典

- raw: `LENCHI_第二章 デジタルツールで知的生産を加速する`、`LENCHI_Day1時点のKozaneba`、`LENCHI_Day3時点のKozaneba`、`LENCHI_Day7`、`LLMを使いこなすエンジニアの知的生産術(講演資料)`、`2026-05-03-mindtrellis-connectingdots-GPT.txt`
