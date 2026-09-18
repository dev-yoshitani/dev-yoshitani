# dev-yoshitani

**航空宇宙を学ぶ学生 | Aerospace student · Python & software development**

宇宙・衛星通信に関心があり、Pythonによるシミュレーションや、AI APIを使ったツールを開発しています。
航空宇宙の学びとソフトウェア開発を結びつけ、通信やデータ処理の課題に取り組むことを目指しています。

## Space & satellite communications

### [MedLink-LEO](https://github.com/dev-yoshitani/medlink-leo)

低軌道衛星との通信が途切れる条件下で、模擬医療データを期限内に届ける手法を比較するPythonシミュレーターです。
軌道伝播や地上局の可視時間、通信容量の計算に基づき、送信順序と配送経路を評価します。

**技術:** Python · Skyfield / SGP4 · RF link budget · Streamlit · pytest

[設計と構成](https://github.com/dev-yoshitani/medlink-leo/blob/main/docs/architecture.md) · [評価方法・結果](https://github.com/dev-yoshitani/medlink-leo/blob/main/docs/methodology.md) · [デモの起動方法](https://github.com/dev-yoshitani/medlink-leo#interactive-demo)

*合成データを用いた工学シミュレーションです。実衛星での運用実績や臨床利用を示すものではありません。*

<!-- Add future public space projects here with their purpose, implementation, evidence, and limitations. -->

## Software projects

| プロジェクト | 内容・実装のポイント |
| --- | --- |
| [Gemini Video Analyzer](https://github.com/dev-yoshitani/gemini-video-analyzer) | Windows向けの録画・動画解析・文字起こし・PDF出力ツール。PC内での場面選別、Gemini API連携、中断後の安全な再開処理を実装。 |
| [Japanese Writing for Codex](https://github.com/dev-yoshitani/japanese-writing-codex-skill) | 事実・数値・書き手の文体を保つ日本語執筆支援スキル。文章作成規則の策定と、Pythonによる任意の検証機能を実装（v2はプレリリース）。 |
| [Codex Workflow — extended fork](https://github.com/dev-yoshitani/codex_workflow) | [viettran-edgeAI版](https://github.com/viettran-edgeAI/codex_workflow)を拡張したフォーク。タスク状態の保存、実行範囲の制御、検証、再起動後の復旧、再現可能なリリース手順を追加。 |


## Development approach

- **Python:** シミュレーション、データ処理、CLI・アプリの実装。
- **AI integration:** API連携に加え、送信するデータの確認やエラー時の再試行・再開を設計。
- **Verification:** テスト、GitHub Actions、再現手順、前提条件・限界を成果物とともに記録。

小さく試せて、実装と検証結果を追える成果物を大切にしています。

*Studying aerospace and building Python simulations and practical AI tools, with an interest in space and satellite communications.*
