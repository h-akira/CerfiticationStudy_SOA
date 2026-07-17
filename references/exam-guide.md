# SOA-C03 試験ガイド（AI参照用リファレンス）

> このファイルは **AI（Claude）が学習ノートを作成する際の参照情報**。
> 出典: [AWS公式試験ガイド (SOA-C03)](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html)
> 取得日: 2026-07-17

## 試験概要

| 項目 | 内容 |
|------|------|
| 正式名称 | **AWS Certified CloudOps Engineer - Associate** |
| 旧称 | AWS Certified SysOps Administrator - Associate |
| 試験コード | **SOA-C03**（2025-09-30 開始。SOA-C02 は 2025-09-29 まで） |
| 採点対象 | **50問** |
| 採点対象外 | 15問（識別不可） |
| 設問形式 | 択一（4択・正答1）／複数選択（5択以上・正答2つ以上） |
| **試験ラボ** | **なし**（SOA-C02 にあった実技ラボは廃止。C03 は選択式のみ） |
| 合格ライン | **720 / 1000**（スケールドスコア） |
| 採点モデル | **補正スコアリング**（ドメイン別の足切りなし、総合点のみ） |
| 無回答 | 不正解扱い（**推測でも必ず埋める**。ペナルティなし） |

## 出題ドメインと比重

| ドメイン | SOA-C03 | SOA-C02 | 差分 |
|----------|---------|---------|------|
| 1. モニタリング・ロギング・**分析**・修復・**パフォーマンス最適化** | **22%** | 20% | ↑ +2 / 名称拡大 |
| 2. 信頼性とビジネス継続性 | **22%** | 16% | **↑ +6** |
| 3. デプロイ・プロビジョニング・自動化 | **22%** | 18% | **↑ +4** |
| 4. セキュリティとコンプライアンス | 16% | 16% | → |
| 5. ネットワークとコンテンツ配信 | 18% | 18% | → |
| ~~6. コストとパフォーマンス最適化~~ | **廃止** | 12% | **→ 1.3 に統合** |

## C02 → C03 の変更点（SAP保有者・C02知識がある人向けの差分）

### ドメイン構成
- **旧 Domain 6（コストとパフォーマンス最適化, 12%）が独立ドメインとして廃止** → Task 1.3 に統合
  - 消えたのではなく **ドメイン1に吸収された**ので、コスト最適化の学習は引き続き必要
- **Domain 2（信頼性・BC）が 16% → 22% と大幅増**。ここが最大の強化ポイント

### 追加された内容
| Task | 追加内容 |
|------|----------|
| 1.1 | **CloudWatch Agent** の設定・管理（EC2 / ECS / EKS からメトリクス・ログ収集） |
| 3.1 | **CloudFormation および AWS CDK** によるスタック管理 |
| 4.1 | コンプライアンス要件の**強制**（リージョン・サービスの選択制限など） |
| 5.3 | **CloudWatch ネットワークモニタリング**の設定・分析 |

### 削除された内容
- Task 5.2: **S3 静的ウェブサイトホスティング**の設定

### 再分類
- Task 4.2 の **VPN → Task 5.1 へ移動**
- Task 6.1 / 6.2 → **Task 1.3 へ移動**

## 出題範囲のAWSサービス（In-Scope）

> **注目**: C03 で新しめのサービスが範囲入りしている（下記 ★）。SAP取得時になかった可能性が高い。

### Management and Governance（SSM含む・最重要カテゴリ）
AWS Auto Scaling / **AWS CDK** / AWS CloudFormation / AWS CloudTrail / Amazon CloudWatch /
AWS Compute Optimizer / AWS Config / AWS Control Tower / **AWS DevOps Agent ★** /
AWS Health Dashboard / **Amazon Managed Grafana ★** / **AWS Managed Service for Prometheus ★** /
AWS Organizations / AWS RAM / AWS Service Catalog / SCPs / **AWS Systems Manager** /
AWS Trusted Advisor / **Amazon VPC IPAM ★**

### Compute / Containers
Amazon EC2 / **Amazon EC2 Image Builder** / AWS Lambda
Amazon ECR / Amazon ECS / Amazon EKS

### Network and Content Delivery
**Amazon Application Recovery Controller ★** / AWS Client VPN / Amazon CloudFront /
Elastic IP / AWS Global Accelerator / AWS PrivateLink / Amazon Route 53 /
**Route 53 Resolver DNS Firewall ★** / AWS Site-to-Site VPN / AWS Transit Gateway /
Amazon VPC / VPC endpoints / VPC Flow Logs / VPC peering / **VPC Reachability Analyzer**

### Security, Identity, and Compliance
ACM / EC2 security groups / Egress-only IGW / ELB / GuardDuty / IAM Access Analyzer /
IAM Identity Center / IAM / Inspector / Internet gateways / KMS / Macie /
AWS Network Firewall / NAT gateways / Network ACLs / **AWS Secrets Manager** /
**AWS Security Agent ★** / AWS Security Hub / AWS Shield / AWS WAF

### Storage
AWS Backup / Amazon EBS / Amazon EFS / Amazon FSx / Amazon S3 / AWS Storage Gateway

### Database
Amazon Aurora / **Aurora Serverless v2** / DynamoDB / DAX / ElastiCache / Amazon RDS / **RDS Proxy**

### Analytics / Application Integration / その他
Amazon Athena / Amazon Data Firehose
Amazon EventBridge / Amazon SNS / Amazon SQS / AWS Step Functions
Amazon SES
AWS Cost and Usage Reports / AWS Cost Explorer / Savings Plans
AWS X-Ray / **Kiro ★**
**Amazon Bedrock ★**
AWS DataSync

## 想定受験者像

- AWSでのデプロイ・管理・トラブルシュート・ネットワーク・セキュリティの経験 **1年**
- システム管理者などの運用系ロールの経験 **1年以上**
- スクリプト言語1つ、主要OS 1つに習熟
- コンテナ／オーケストレーションの基礎、CI/CD・Git の理解

### 出題されない（Out of Scope）タスク
分散アーキテクチャの**設計** / CI/CDパイプラインの**設計** / ハイブリッド・マルチVPCネットワークの**設計** /
ソフトウェア開発 / セキュリティ・コンプライアンス要件の**定義** / ランサムウェア防御戦略の策定 /
リソースキャパシティの評価・計画 / コスト・TCO分析 / 請求管理

> **SAP保有者への注意**: SAPは「**設計**」を問うが、SOAは「**運用**」を問う。
> 上記の通り設計系タスクは明示的に範囲外。
> 「最適なアーキテクチャを選べ」ではなく「**この症状をどう直すか / どう運用するか**」が問われる。

## ノート作成時の指針

- 上記の **In-Scope サービス**から逸脱しない（Out-of-Scope のサービスに深入りしない）
- ドメイン比重を優先度の参考にする（1〜3 が各22%で全体の66%）
- ★ の新規サービスは SAP 取得時（半年以上前）に範囲外だった可能性が高く、**要注意**
- 実技ラボは廃止されたため、**手順の丸暗記より判断・切り分けの理解**を重視する
