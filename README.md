# Systems Notes

分散システム、Web、データベース、OS、ネットワーク、クラウドに関する  
**技術的考察・設計思考・研究メモ**をまとめたノート集。

本リポジトリは学習ログではなく、  
「なぜその設計が選ばれるのか」「壊れたときに何が起きるのか」を中心に整理する。

---

## Motivation

大規模なWebサービスやクラウドシステムは、  
単なるプログラムの集合ではなく **分散システム** として振る舞う。

- ネットワーク遅延
- 部分故障
- 一貫性・可用性・分断耐性のトレードオフ

これらの制約を前提に設計・実装・運用を行う必要がある。

本リポジトリでは、  
**Web開発・データベース設計・OS/ネットワーク・クラウド設計**を横断しながら、  
分散システムの理解を深め、研究・実装に繋げることを目的とする。

---

## Scope / Topics

- Distributed Systems
- Web / API Architecture
- Database Design
- OS / Network
- Cloud Architecture
- Software Architecture
- Reliability / Scalability

---

## Repository Structure

```text
systems-notes/
├── distributed/     # 分散システム全般（整合性・故障・合意など）
├── web/             # Web / API / ステートレス設計
├── database/        # DB設計・トランザクション・レプリケーション
├── os-network/      # OS・ネットワーク・レイテンシ
├── cloud/           # クラウド・スケーラビリティ設計
├── research/        # 研究テーマ・実験メモ
├── study-plan.md    # 学習計画
└── README.md
```

## Writing Policy

- 書籍や資料の要約は行わない
- 「なぜそうなるのか」「別の設計案は何か」を重視する
- 実装・実験・実務・研究との接続を意識する
- 各ノートは A4 1〜2枚程度で簡潔にまとめる

## Study Plan

- 2024-12 〜 2025-03 の学習計画
- → study-plan.md

## Notes

- 各ノートはテーマ単位で整理されている
- 実装コードは別リポジトリで管理し、本リポジトリでは思考・設計を記録する

## Background
- Webアプリケーション開発経験
- 分散システム・クラウド・コンピュータシステムに関心
