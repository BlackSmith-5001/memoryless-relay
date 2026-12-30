# The Memoryless Relay — Exploratory Research & Proposed Experimental Framework
## 記憶なきリレー ― 探索的研究と実験設計案

記憶を持ち越さないLLMエージェントが、引き継ぎ資料だけを頼りに長い作業を交代で続けるとき、何が伝わり、何が伝わらないのか。

## この公開の位置づけ
- 非公開の予備的な観察(1系列、条件は未統制)をもとに、研究課題を設定しました。
- **原資料は非公開で、第三者による検証は行われていません。** ここにある記述を、実証された結果として扱わないでください。
- 公開するのは、研究課題、方法の概要、観察の要約、実験設計案です。

## 研究課題
予備観察では、道順や操作手順のような知識は引き継がれる一方、「決定の前に確認する」のような注意事項は、書き残しても繰り返し実行されない様子が見られました。

1. 複数世代のエージェントが引き継ぎ資料を作り更新するとき、どの種類の知識が定着し、どの種類の失敗が再発するのか。
2. 情報の書き方や提示する時点を変えると、再発を抑えられるのか。

## 研究協力者を募集しています
実験設計の批評、失敗の分類と判定の定義、先行研究の整理、自分の環境での追試に関心のある方は、Issueで声をかけてください。

## 目次
- [METHODOLOGY.md](METHODOLOGY.md): 予備観察の方法の概要
- [OBSERVATIONS.md](OBSERVATIONS.md): 予備観察の要約
- [RESEARCH_PLAN.md](RESEARCH_PLAN.md): 実験設計案
- [LIMITATIONS.md](LIMITATIONS.md): 限界
- [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md): 公開方針

## Summary (English)
What survives, and what gets lost, when fresh LLM agent sessions relay a long task using only written handoff notes? This repository presents research questions and a proposed experimental design motivated by a private, uncontrolled preliminary observation. The source materials are not public and nothing here has been independently verified. Collaborators are welcome.
