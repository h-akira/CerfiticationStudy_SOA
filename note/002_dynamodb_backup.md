# DynamoDB のバックアップと復元

> 第 2 分野「信頼性と事業の継続性」（比重 22%）★頻出
>
> DynamoDB のバックアップは **PITR / オンデマンド / AWS Backup / Export to S3** の
> 4つが登場する。試験では「この要件ならどれか」を選ばせる問題が出るので、
> **それぞれが何を解決する機能なのか**を押さえるのが最短ルート。

---

## 0. 前提知識：そもそも何に困るのか

バックアップの話に入る前に、DynamoDB で「困ること」は大きく2種類ある。
この2つは**別の困りごと**であり、**別の機能**で解決する。ここを混ぜると全部わからなくなる。

| 困りごと | 具体例 | 解決する機能 |
|---|---|---|
| **① 直前のミスを取り消したい** | 「30分前にバッチのバグで全レコードを上書きしてしまった。30分前の状態に戻したい」 | **PITR**（継続的バックアップ） |
| **② 定期的に取って長く保管したい** | 「監査対応で、毎日1回スナップショットを取り、1年保管し、その後も安く残したい」 | **オンデマンドバックアップ / AWS Backup** |

①は「**巻き戻し**」、②は「**保管**」。
PITR は巻き戻し専用の機能なので、②の要件（毎日1回・1年保管）には**構造的に使えない**。
後述するが、試験の引っかけはほぼここを突いてくる。

### 用語の整理（初出で定義）

SOA の DynamoDB バックアップ問題に出てくる用語を先に潰しておく。

- **PITR (Point-In-Time Recovery / ポイントインタイムリカバリ)**
  「任意の**時点**（Point In Time）に戻す」機能。DynamoDB が裏で変更を記録し続けており、
  秒単位で「◯月◯日 14:32:05 の状態」を指定して復元できる。
- **オンデマンドバックアップ**
  「今この瞬間のテーブル丸ごとコピー」を手動または自動で1個作る機能。
  写真を撮るイメージ。PITR が「録画」ならこちらは「静止画」。
- **Vault（ボールト＝金庫室）**
  AWS Backup で、バックアップを**しまっておく入れ物**。
  ※「ボールド」ではなく **Vault（ボールト）**。銀行の金庫室の意味。
- **Backup Plan（バックアッププラン）**
  「いつ取るか・どれだけ保つか」の**ルール**。
- **Recovery Point（リカバリポイント）**
  Vault の中に入っている**バックアップ1個1個**のこと。
  AWS Backup の画面では「バックアップ」ではなく「リカバリポイント」と呼ばれる。
- **コールドストレージ**
  滅多に読まない古いデータを**安く**置いておく階層。取り出しに時間がかかる代わりに安い。
  対義語は**ウォームストレージ**（すぐ読める通常の階層）。

---

## 1. 全体像

```mermaid
graph TD
    T[DynamoDB テーブル]

    T -->|巻き戻したい| PITR["PITR / 継続的バックアップ<br/>最大35日・秒単位"]
    T -->|保管したい| OD["オンデマンドバックアップ<br/>スナップショット"]
    T -->|分析したい| EX["Export to S3<br/>※PITR有効が前提"]

    OD -->|★デフォルト| VAULT["Backup Vault（Default）<br/>arn:aws:backup"]
    OD -.->|カスタマイズで明示選択<br/>（旧機能）| DDBB["DynamoDB 管理のバックアップ<br/>arn:aws:dynamodb"]

    PITR -->|復元| NEW1["新しいテーブル"]
    VAULT -->|復元| NEW2["新しいテーブル"]
    DDBB -->|復元| NEW3["新しいテーブル"]
    EX --> S3[("自分の S3 バケット")]

    style PITR fill:#cce5ff,stroke:#6c8ebf,color:#000
    style OD fill:#cce5ff,stroke:#6c8ebf,color:#000
    style DDBB fill:#e0e0e0,stroke:#888,color:#000
    style VAULT fill:#ccffcc,stroke:#82b366,color:#000
    style EX fill:#ffe6cc,stroke:#d79b00,color:#000
    style S3 fill:#ffe6cc,stroke:#d79b00,color:#000
```

> 図の色: 🟩 緑 = AWS Backup（**現在のデフォルト**） / 🟦 青 = DynamoDB 標準機能 /
> ⬜ グレー = 旧方式（明示的に選ばないと使われない） /
> 🟧 オレンジ = **自分の S3 に出る**唯一のルート（Export to S3）

**最重要ポイント: どのルートで復元しても、行き先は必ず「新しいテーブル」**。
既存テーブルへの上書き復元は**どの機能でもできない**（AWS Backup のドキュメントに
"restores are nondestructive. You can't overwrite an existing table" と明記）。

---

## 2. PITR（ポイントインタイムリカバリ）

### 何を解決する機能か

**「やらかしを巻き戻す」機能。**

たとえば、バッチのバグで 14:30 にテーブルのデータを壊してしまったとする。
オンデマンドバックアップを前日の深夜に取っていたとしても、
そこまで戻すと**その日1日分の正常な更新も全部消える**。

PITR を有効にしておくと、DynamoDB が裏で**変更を継続的に記録し続けている**ので、
「14:29:59 の状態」をピンポイントで指定して復元できる。これが PITR の価値。

```mermaid
graph LR
    A["14時00分<br/>正常"] --> B["14時29分59秒<br/>正常"]
    B --> C["14時30分<br/>バグでデータ破壊"]
    C --> D["14時45分<br/>障害に気づく"]
    D -.->|PITR で任意の秒を指定して復元| B

    style A fill:#ccffcc,stroke:#82b366,color:#000
    style B fill:#ccffcc,stroke:#82b366,color:#000
    style C fill:#ffcccc,stroke:#b85450,color:#000
    style D fill:#ffcccc,stroke:#b85450,color:#000
```

> 図の色: 🟩 緑 = 正常な状態（＝戻りたい先） / 🟥 赤 = 壊れた状態
>
> 前夜のオンデマンドバックアップまで戻すと**その日の正常な更新も全部消える**。
> PITR なら「14時29分59秒」をピンポイントで指定できる ← これが PITR の価値。

### 有効化はスイッチ1つ

```bash
aws dynamodb update-continuous-backups \
  --table-name Music \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true
```

**ここが重要**: PITR は「**ON か OFF か**」しかない。
「毎日1回」「毎週」のような**スケジュールという概念が存在しない**。
常時記録しっぱなしだから、そもそもスケジュールが要らない。

### ★制約（試験で問われるのはここ）

| 制約 | 内容 |
|---|---|
| **保持期間は最大 35 日** | `RecoveryPeriodInDays` で **1〜35日**の範囲で設定可能。**36日以上は不可** |
| **スケジュール設定が存在しない** | ON/OFF のみ。「24時間ごとに実行」のような指定はできない |
| **ライフサイクル/コールドストレージが存在しない** | 35日を過ぎたら単に消える。安い階層に移す概念がない |
| **復元先は必ず新テーブル** | 既存テーブルへの上書き不可 |
| **復元時に KMS キーは指定できるが、PITR「有効化時」には指定しない** | ★後述 |
| **復元できるのは5分前まで** | `LatestRestorableDateTime` は**現在時刻の約5分前**。直前1分前には戻せない |
| **テーブル削除時** | **システムバックアップ**が自動作成される（★後述） |

### ★ テーブル削除時の「システムバックアップ」

**「PITR 有効なテーブルを消したら、PITR の記録ごと消えて終わりなのか？」への答え。**

PITR は「テーブルが存在している前提」の機能に見えるので、テーブルを削除したら
記録も道連れになりそうに思える。しかしそうはならない。

**PITR が有効なテーブルを削除すると、DynamoDB が自動的に
「システムバックアップ（system backup）」というスナップショットを作成する。**

| 項目 | 内容 |
|---|---|
| 名前 | **`テーブル名$DeletedTableBackup`**（固定の命名規則） |
| 中身 | **削除直前**のテーブルのスナップショット |
| 保持期間 | **35日間** |
| 料金 | **無料**（追加費用なし） |
| 作られる条件 | **PITR が有効なテーブルを削除したとき**のみ |

これのおかげで、**テーブルを誤って削除しても35日以内なら復元できる**。
「PITR を有効にしておく」ことは、誤削除に対する保険にもなっている。

#### ★ これは AWS Backup でも「オンデマンドバックアップ」でもない

紛らわしいので明確に区別する。**システムバックアップは第3のカテゴリ**。

| | システムバックアップ | オンデマンドバックアップ | AWS Backup |
|---|---|---|---|
| 誰が作る | **DynamoDB が自動で** | ユーザーが手動で | Plan のスケジュールで自動 |
| きっかけ | **PITR 有効なテーブルの削除** | `create-backup` を叩く | スケジュール到来 |
| 保存先 | DynamoDB 側 | DynamoDB 側 | **Vault** |
| 保持期間 | **35日で自動消滅** | **消すまで永久** | Plan のライフサイクル次第 |
| 料金 | **無料** | 課金あり | AWS Backup で課金 |
| 名前 | **`名前$DeletedTableBackup`** で固定 | 自分で付ける | 自動採番 |

**Vault には入らない**ので、AWS Backup コンソールを探しても出てこない。
DynamoDB コンソールの「バックアップ」から探すことになる。

> 復元できるのは**単一の時点（削除直前）のみ**。
> システムバックアップはスナップショット1個なので、
> 「削除の3日前の状態」のような**任意時点の指定はできない**点に注意。

### ★★ PITR と暗号化の関係（頻出の引っかけ）

**「PITR を有効化する際に、カスタマーマネージド KMS キーで暗号化する」という選択肢は誤り。**

理由を理解しておくと迷わない:

- PITR は**テーブルそのものの継続的バックアップ**であり、
  その暗号化は**元テーブルの暗号化設定にそのまま従う**
- `update-continuous-backups` API に**KMSキーを指定するパラメータは存在しない**
- つまり「PITR 有効化＋KMSキー指定」という操作自体が**実在しない**

暗号化を明示的に指定するのは、
- **テーブル作成時**（SSE 設定）
- **復元時**（`--sse-specification-override`）
- **AWS Backup の Vault 作成時**

の3箇所。「PITR 有効化時」は入っていない。

---

## 3. オンデマンドバックアップ

「今の状態のフルバックアップを1個作る」機能。
パフォーマンスに影響を与えず、テーブルサイズに関係なく作成される。

```bash
aws dynamodb create-backup --table-name Music --backup-name MusicBackup
```

保持期間の上限はない（消すまで残る）。
ただし**これ単体では「毎日自動で取る」ことができない**。
自動化しようとすると EventBridge + Lambda を自前で組むことになる。
→ **だから AWS Backup を使う。**

### ★★ 現在のマネコンでは「AWS Backup 管理」がデフォルト（重要・実機の話）

**ここは古い情報が出回っているので注意。実際にマネコンを触ると気づく。**

DynamoDB コンソールでバックアップを取ろうとすると、
**「バックアップの管理: AWS Backup」「バックアップボールト: Default」** と表示され、
一見**「AWS Backup 経由でしかバックアップが取れない」ように見える**。

これは**設定ミスでも異常でもなく、現在の標準的な状態**。理由は次の通り。

#### なぜそうなるのか: Advanced DynamoDB backup

- **2021年11月21日より前に Backup Vault を作ったことがないアカウント**では、
  **「Advanced DynamoDB backup（高度な DynamoDB バックアップ）」がデフォルトで有効**
- 新しめのアカウントは**ほぼ全部この状態**＝最初から AWS Backup 管理がデフォルト
- **Default Vault** は自分で作らなくても AWS が用意している Vault。
  だから「ボールトを作った覚えがないのに Default と出る」

#### DynamoDB 管理のバックアップも「隠れているだけ」で選べる

旧来の DynamoDB 管理（`arn:aws:dynamodb`）のバックアップが消えたわけではない。
**デフォルト設定の裏に隠れている**。

```mermaid
graph TD
    A["DynamoDB コンソール → バックアップ<br/>→ バックアップの作成<br/>→ オンデマンドバックアップを作成"] --> B{"設定の選択"}
    B -->|"デフォルト設定"| C["AWS Backup 管理<br/>arn:aws:backup<br/>Default Vault に入る<br/>（ウォームストレージのみ）"]
    B -->|"設定をカスタマイズ"| D{"さらに選択"}
    D -->|"そのまま"| E["AWS Backup 管理<br/>＋コールドストレージ移行が選べる"]
    D -->|"Backup with DynamoDB"| F["DynamoDB 管理（旧機能）<br/>arn:aws:dynamodb"]

    style C fill:#ccffcc,stroke:#82b366,color:#000
    style E fill:#ccffcc,stroke:#82b366,color:#000
    style F fill:#e0e0e0,stroke:#888,color:#000
    style B fill:#ffe6cc,stroke:#d79b00,color:#000
    style D fill:#ffe6cc,stroke:#d79b00,color:#000
```

**ポイント**:
- **「デフォルト設定」のまま進む → AWS Backup 管理**（Default Vault、ウォームのみ）
- **コールドストレージへの移行を使いたい → 「設定をカスタマイズ」が必要**
- **旧来の DynamoDB 管理で取りたい → 「設定をカスタマイズ」→「Backup with DynamoDB」**

#### Advanced DynamoDB backup で何が解禁されるか

有効だと、以下が使えるようになる（＝旧 DynamoDB 管理ではできないこと）。

- **コールドストレージへの階層移動**（コスト削減）
- **コスト配分タグ**（Cost Explorer で分析可能）
- **クロスリージョンコピー / クロスアカウントコピー**
- **バックアップが元テーブルのタグを継承**（タグベースの権限制御・SCP が効く）

CLI での確認・有効化はリージョン設定で行う。

```bash
# 確認: ResourceTypeManagementPreference と ResourceTypeOptInPreference の
# 両方が "DynamoDB": true なら有効
aws backup describe-region-settings
```

> **試験対策的には**: 設問は「AWS Backup で Vault と Plan を作る」前提で書かれる。
> 実機でデフォルトが AWS Backup 管理になっているのは、その前提と整合している。

### ★ PITR と AWS Backup は「重複」ではなく「補完」

「両方有効にしたら二重にお金がかかるのでは？ どちらか一方にすべきでは？」
という疑問に対する AWS の公式見解。

- **AWS Backup（定期スナップショット）と PITR（継続的バックアップ）は別物で、
  互いを置き換えない**
- 両方有効にすると**両方課金される。しかしそれは意図された補完的な保護**であって、
  無駄な重複ではない

| | PITR | AWS Backup |
|---|---|---|
| 目的 | **短時間の運用復旧**（誤操作の巻き戻し） | **長期保管・DR・コンプライアンス** |
| 粒度 | 秒単位・連続 | スナップショット（定期） |
| 期間 | 最大35日 | 年単位も可 |

**「定期スナップショットだけで要件を満たせるなら、PITR を切ってコスト削減してよい」**
とも明記されている。逆に言えば、
**「35日以内の誤操作を秒単位で戻したい」なら PITR は AWS Backup では代替できない。**

---

## 4. AWS Backup ★本命

### 何を解決する機能か

オンデマンドバックアップには「スケジュール」も「ライフサイクル」もない。
DynamoDB 単体では、**「毎日取って、1年経ったら安い階層に移して、7年保管」**
みたいな運用ができない。

AWS Backup は、その**スケジュール管理・保管期間管理・暗号化・アクセス制御**を
まとめて面倒見てくれるマネージドサービス。DynamoDB だけでなく EBS、RDS、EFS なども
同じ仕組みで一元管理できる。

### ★★ Vault と Plan の役割分担（最頻出）

**ここを間違えると問題が解けない。** 何をどっちで設定するかが問われる。

```mermaid
graph LR
    subgraph PLAN["Backup Plan（ルール）"]
        S["スケジュール<br/>例: 日次 Daily"]
        L["ライフサイクル<br/>例: 365日後にコールドへ"]
    end

    subgraph VAULT["Backup Vault（入れ物）"]
        K["暗号化<br/>KMS キー"]
        P["アクセスポリシー"]
        VL["Vault Lock"]
    end

    subgraph ASSIGN["Resource Assignment（対象）"]
        R["DynamoDB テーブル<br/>リソースID or タグ"]
    end

    PLAN -->|保存先として指定| VAULT
    ASSIGN -->|プランに割り当て| PLAN

    style VAULT fill:#cce5ff,stroke:#6c8ebf,color:#000
    style PLAN fill:#ccffcc,stroke:#82b366,color:#000
    style ASSIGN fill:#ffe6cc,stroke:#d79b00,color:#000
    style K fill:#fff,stroke:#6c8ebf,color:#000
    style P fill:#fff,stroke:#6c8ebf,color:#000
    style VL fill:#fff,stroke:#6c8ebf,color:#000
    style S fill:#fff,stroke:#82b366,color:#000
    style L fill:#fff,stroke:#82b366,color:#000
    style R fill:#fff,stroke:#d79b00,color:#000
```

| | **Vault（ボールト）** | **Plan（プラン）** |
|---|---|---|
| 正体 | 保存先の**入れ物** | いつ・どう保つかの**ルール** |
| ここで設定するもの | **暗号化 KMS キー**<br/>アクセスポリシー<br/>Vault Lock | **スケジュール**（日次など）<br/>**ライフサイクル**（コールド移行）<br/>保存先 Vault の指定 |
| ここで設定**しない**もの | スケジュール ✗<br/>ライフサイクル ✗ | 暗号化キー ✗ |

**覚え方: 「Vault = 金庫（＝鍵＝暗号化）」「Plan = 予定表（＝スケジュール）」**

金庫に「毎日9時に」と書いてあったら変でしょ、という理解でいい。
金庫は鍵をかける場所、予定表は時間を決めるもの。

### 設定の順番

**Vault が先、Plan が後**。Plan は保存先として Vault を指定するので、
Vault が存在しないと Plan が作れない。

```mermaid
sequenceDiagram
    participant U as CloudOps エンジニア
    participant V as Backup Vault
    participant P as Backup Plan
    participant D as DynamoDB テーブル

    U->>V: 1. Vault 作成<br/>（カスタマーマネージドKMSキーで暗号化）
    U->>P: 2. Plan 作成<br/>（日次スケジュール + 365日でコールド移行）
    P->>V: 保存先として Vault を指定
    U->>P: 3. リソースを割り当て（Assign）
    P->>D: 対象は このテーブル（ID or タグ）
    Note over P,D: 以降、ルールに従い自動でバックアップ実行
```

### ライフサイクル（コールドストレージ）

Plan のライフサイクル設定で「◯日後にコールドストレージへ移行」を指定する。

- **ウォームストレージ**: すぐ復元できる通常の階層
- **コールドストレージ**: 安いが取り出しに時間がかかる階層

**★ 制約: コールドストレージへ移行したバックアップは、最低 90 日間はコールドに置く必要がある。**
つまり「365日後にコールドへ移行 → その5日後に削除」のような設定はできない。
保持期間は最低でも **移行日数 + 90日** 必要（365日で移行するなら、保持は455日以上）。

DynamoDB 単体だと 35日（PITR）を超える長期保管はしんどいが、
AWS Backup を使えば 1年でも 7年でも Plan の設定だけで済む。

---

## 5. ★ Vault からの復元はどうなるか

質問の本題。**「バックアップは取れたが、いざ戻すときに何が起きるか」** が
運用者としての本番であり、SOA でも問われる。

### 復元の流れ

```mermaid
sequenceDiagram
    participant U as CloudOps エンジニア
    participant B as AWS Backup
    participant V as Backup Vault
    participant N as 新しいテーブル

    U->>B: Protected resources → 対象テーブルを選択
    B->>V: Vault 内のリカバリポイント一覧を取得
    V-->>U: リカバリポイント（日時別）を表示
    U->>B: リカバリポイントを選んで「復元」
    U->>B: ・新しいテーブル名を入力（必須）<br/>・復元用 IAM ロールを指定<br/>・暗号化キーを指定
    B->>N: Restore Job 実行（非同期）
    Note over N: ステータス: Creating → Active
    Note over U,N: ⚠ 元テーブルはそのまま残る（上書きされない）
```

コンソールなら **AWS Backup → 保護されたリソース → リカバリポイント選択 → 復元**。
CLI なら `StartRestoreJob`:

```bash
aws backup start-restore-job \
  --recovery-point-arn "arn:aws:backup:us-east-1:123456789012:recovery-point:abcdef12-..." \
  --iam-role-arn "arn:aws:iam::123456789012:role/YourIamRole" \
  --metadata 'TargetTableName=MusicRestored,EncryptionType=KMS,kmsMasterKeyArn=arn:aws:kms:...'
```

指定できるメタデータは `targetTableName` / `encryptionType` / `kmsMasterKeyArn` など。

### ★ 復元は「非破壊」＝必ず新テーブル

**AWS Backup の復元は元のテーブルを上書きしない。** 必ず**別名の新テーブル**が生える。

これは運用上とても重要で、「テーブルを復元する」＝「はい元通り」ではない。
実際には次のような**切り替え作業**が必要になる:

1. `Music-restored` という名前で復元される
2. アプリが見ているのは `Music` のまま → **まだ何も直っていない**
3. アプリの向き先を変えるか、元テーブルを消して同名で復元し直すか、
   データを移し替えるかの判断が必要

つまり **RTO（復旧時間）には、この切り替え作業の時間が含まれる**。
「AWS Backup があるから即復旧できる」わけではない、というのが運用者の視点。

### ★★ 復元されない設定（頻出）

**Vault からの復元は、内部的には「オンデマンドバックアップからの復元」を使う。**
そのため、**テーブルの中身（データ）は戻るが、周辺設定は戻らない。**

| 復元されないもの | なぜ困るか |
|---|---|
| **Auto Scaling ポリシー** | 復元後は無効。負荷が来てもスケールせずスロットリング |
| **タグ** | タグでバックアップ対象を指定していた場合、**復元したテーブルがバックアップ対象から外れる**（重要） |
| **IAM ポリシー** | テーブル固有のポリシーは再設定が必要 |
| **CloudWatch メトリクス / アラーム** | 監視が付いていない状態で本番投入されうる |
| **TTL 設定** | 期限切れ削除が止まる |
| **DynamoDB Streams 設定** | Stream 起動の Lambda が動かない |
| **PITR 設定** | 復元したテーブルは PITR が OFF から始まる |
| **テーブルクラス** | 復元後は必ず **DynamoDB Standard** になる（Standard-IA だった場合は戻らない） |

**タグが復元されない点は特に効いてくる。**
Plan へのリソース割り当てをタグ（例: `backup=aws-backup`）でやっていると、
復元したテーブルにはタグが付いていない
→ **復元したテーブルがバックアップされない状態で本番稼働する**という事故になる。

**推奨される対策**: 復元後に再設定が必要な項目（Auto Scaling、タグ、アラーム等）は、
CLI スクリプトや IaC（CloudFormation / Terraform）で**即座に流せるよう準備しておく**。
復元手順書に「復元して終わり」と書かない。

### 復元時に指定できる（上書きできる）もの

逆に、復元時に**元と変えられる**ものもある。

- **暗号化モード**: `--sse-specification-override` で指定
  - AWS 所有キー / AWS マネージドキー / カスタマーマネージドキー を選べる
- **課金モード**: `--billing-mode-override`（PROVISIONED ↔ PAY_PER_REQUEST）
- **プロビジョンドキャパシティ**: `--provisioned-throughput-override`
- **セカンダリインデックスの除外**: `--global-secondary-index-override '[]'`
  - **インデックスを除外すると復元が速く・安くなる**（RTO を縮めたいときの手段）
  - ただし**新しいインデックスは作れない**（既存と一致する必要がある）

### 別リージョン / 別アカウントへの復元

**先にバックアップをコピーしてから、コピー先で復元する。** 直接は復元できない。

```mermaid
graph LR
    V1["Vault<br/>（us-east-1 / アカウントA）"] -->|1. Copy| V2["Vault<br/>（us-west-2 / アカウントB）"]
    V2 -->|2. Restore| T["新テーブル"]
```

- 別アカウントへコピーするには、**コピー先アカウントが事前に許可**する必要がある
- **クロスリージョン復元では `sse-specification-override` が必須**（同一リージョンでは任意）
- 元テーブルと同じキーで暗号化したいなら、**マルチリージョンキー**が必要
  （AWS 所有キー・AWS マネージドキーはマルチリージョンキーになれない）
- 別アカウントで同じキーを使いたいなら、**キーを共有**する必要がある
  （AWS 所有キー・AWS マネージドキーは共有不可）

### 復元中の注意

- 復元中に **IAM ロールのポリシーを変更・削除しない**。書き込み権限を外すと復元が失敗する
- 復元中に **KMS キーを無効化・削除しない**。復元が失敗する
- 復元完了後なら、キーの変更も古いキーの削除もして良い

---

## 6. ★「S3 は意識するのか？」→ しない

**PITR も オンデマンドも AWS Backup も、自分の S3 バケットには保存されない。**

- 保存先は **AWS 側のマネージドなストレージ**。ユーザーからは見えない
- **バケットを作る必要はない**
- **S3 の料金は発生しない**（DynamoDB または AWS Backup のバックアップ料金として課金）
- 「コールドストレージ」も自分で Glacier を設定するのではなく、
  AWS Backup が内部でやってくれる階層。**ユーザーは日数を指定するだけ**

### ただし「S3 を意識する機能」もある → Export to S3

ここが混同ポイント。**復元系とは別物**。

| 機能 | 保存先 | 用途 | ファイル形式 |
|---|---|---|---|
| PITR / オンデマンド / AWS Backup | **AWS マネージド（見えない）** | **障害復旧・誤操作からの復元** | 非公開 |
| **Export to S3** | **自分の S3 バケット** | **分析・他システムへの連携** | DynamoDB JSON / ION |

- **「復元したい」→ Backup / PITR**
- **「Athena や Glue で分析したい」「他システムに渡したい」→ Export to S3**

**★ Export to S3 は PITR が有効になっていることが前提条件。**
（過去の任意時点をエクスポートする機能なので、PITR の記録が要る）

Export to S3 は**テーブルの読み取りキャパシティを消費しない**のもポイント
（フルスキャンで抜くのと違って、本番に影響しない）。

---

## 7. AWS Backup 管理と DynamoDB 管理の違い

同じ「オンデマンドバックアップ」でも、DynamoDB が管理するものと
AWS Backup が管理するものでは挙動が違う。ARN のプレフィックスで見分ける。

> **現在のデフォルトは右列（AWS Backup 管理）**。
> 左列（DynamoDB 管理）は「設定をカスタマイズ → Backup with DynamoDB」で
> 明示的に選んだ場合のみ。→ 詳細は「3. オンデマンドバックアップ」を参照。

| 項目 | DynamoDB 管理（旧）<br/>`arn:aws:dynamodb` | **AWS Backup 管理（デフォルト）**<br/>`arn:aws:backup` |
|---|---|---|
| 保存先 | DynamoDB 側 | **Backup Vault** |
| 暗号化 | テーブルの設定に従う | **Vault の KMS キー**（アクセスポリシー付き） |
| 削除 | DynamoDB コンソールから可 | **Vault からのみ**（DynamoDB コンソールでは消せない） |
| 作成速度 | **即時** | **即時ではない**（時間がかかる） |
| 課金 | DynamoDB | **AWS Backup** |
| 必要な IAM 権限 | `dynamodb:CreateBackup` | `dynamodb:StartAwsBackupJob`<br/>`dynamodb:RestoreTableFromAwsBackup` |

「AWS Backup で取ったのに DynamoDB コンソールから消せない」は
仕様であって障害ではない、というのは運用でハマりやすいポイント。

---

## 8. 要件 → 機能 の紐付け表 ★試験直結

| 要件・症状 | 答え |
|---|---|
| 「◯時間前の状態に戻したい」「誤操作を巻き戻したい」 | **PITR** |
| 「35日以内の任意の秒に戻したい」 | **PITR** |
| **「テーブルを誤って削除した。戻したい」** | **システムバックアップ**（`名前$DeletedTableBackup`）<br/>※PITR が有効だった場合のみ・35日以内 |
| **「24時間ごとに自動でバックアップ」** | **AWS Backup の Plan（スケジュール = 日次）**<br/>※ PITR ではない |
| **「1年後にコールドストレージへ」** | **AWS Backup の Plan（ライフサイクル = 365日）**<br/>※ PITR にライフサイクルは無い |
| **「バックアップを暗号化したい」** | **Vault をカスタマーマネージド KMS キーで暗号化**<br/>※ PITR 有効化時にキー指定は**不可** |
| 「35日を超える長期保管・監査対応」 | **AWS Backup**（PITR は最大35日で不可） |
| 「複数サービス（EBS/RDS/DynamoDB）を一元管理」 | **AWS Backup** |
| 「バックアップを消されたくない（WORM）」 | **Vault Lock** |
| 「Athena で分析したい」 | **Export to S3**（PITR 有効が前提） |
| 「別リージョンに退避したい」 | **AWS Backup の Copy**（コピー → 復元の順） |
| 「復元したらスケールしなくなった」 | **Auto Scaling が復元されない**ため再設定 |
| 「復元したらバックアップ対象から外れた」 | **タグが復元されない**ため再付与 |

---

## 9. 例題の復習（第2分野）

> ECS + DynamoDB。要件は
> ①24時間ごとに自動バックアップ ②1年後にコールドストレージへ ③暗号化する。
> 正しい組み合わせを2つ選べ。

**正解: 「Vault を作ってカスタマーマネージド KMS キーで暗号化」＋「日次スケジュールと
365日ライフサイクルを設定した Plan を作り、Vault を指定し、テーブルを割り当て」**

要件を機能に分解するとこうなる:

| 要件 | どこで設定するか |
|---|---|
| ① 24時間ごと | **Plan** のスケジュール（Daily） |
| ② 1年後にコールド | **Plan** のライフサイクル（365日） |
| ③ 暗号化 | **Vault** の KMS キー |

つまり **Plan と Vault の両方が必要** → だから答えが2つになる。

### 誤答の潰し方

| 誤答 | なぜ違うか |
|---|---|
| Vault にスケジュールとライフサイクルを設定 | **スケジュール/ライフサイクルは Plan の仕事**。Vault は入れ物であって予定表ではない |
| PITR 有効化時に KMS キーで暗号化 | **そんな設定項目は存在しない**。暗号化は Vault 側で行う |
| PITR + ライフサイクル 365日の Plan | **PITR に「24時間ごと」というスケジュール概念がない**。さらに最大35日なので1年保管も不可 |

**引っかけの型は2つだけ**:
1. **Vault と Plan の役割を入れ替えてくる**（暗号化とスケジュールを逆に書く）
2. **PITR で長期保管・定期実行をやらせようとする**（35日の壁を無視させる）

---

## 10. 直前チェックリスト

- [ ] PITR の保持期間は **最大35日**（1〜35日で設定可）
- [ ] PITR に **スケジュールもライフサイクルも存在しない**（ON/OFF だけ）
- [ ] PITR **有効化時に KMS キーは指定できない**（暗号化は Vault か復元時）
- [ ] PITR で戻せるのは **現在時刻の約5分前まで**（`LatestRestorableDateTime`）
- [ ] PITR 有効なテーブルを削除 → **システムバックアップ**が自動作成
  （`名前$DeletedTableBackup` / **35日 / 無料 / Vault には入らない**）
- [ ] システムバックアップは **削除直前の1時点のみ**（任意時点の指定は不可）
- [ ] **Vault = 入れ物 = 暗号化・アクセスポリシー・Vault Lock**
- [ ] **Plan = ルール = スケジュール・ライフサイクル・保存先 Vault 指定**
- [ ] 作る順番は **Vault → Plan → リソース割り当て**
- [ ] コールドストレージは **最低90日**は置く必要がある（移行日数 + 90日以上の保持が必要）
- [ ] 復元は **必ず新テーブル**。上書き不可（＝切り替え作業が RTO に含まれる）
- [ ] 復元されない: **Auto Scaling / タグ / IAM / アラーム / TTL / Streams / PITR設定 / テーブルクラス**
- [ ] **タグが復元されない → 復元したテーブルがバックアップ対象から漏れる**
- [ ] 復元時に上書き可能: **暗号化 / 課金モード / キャパシティ / GSI 除外**
- [ ] **GSI を除外すると復元が速く安くなる**
- [ ] 別リージョン/別アカウントは **コピー → 復元** の順（直接復元は不可）
- [ ] クロスリージョン復元は **sse-specification-override が必須**
- [ ] バックアップは **自分の S3 には保存されない**（S3 を意識しない）
- [ ] **Export to S3 だけは自分の S3 に出る**。用途は**分析**。**PITR 有効が前提**
- [ ] AWS Backup 管理のバックアップは **Vault からしか削除できない**
- [ ] AWS Backup のバックアップは **即時ではない**（DynamoDB 管理は即時）
- [ ] **現在のマネコンは AWS Backup 管理・Default Vault がデフォルト**
  （Advanced DynamoDB backup が 2021年11月以降のアカウントで既定有効）
- [ ] **コールドストレージ移行を使うには「設定をカスタマイズ」が必要**
  （デフォルト設定はウォームのみ）
- [ ] 旧 DynamoDB 管理で取るには **「設定をカスタマイズ」→「Backup with DynamoDB」**
- [ ] **PITR と AWS Backup は補完関係**。両方課金されるが意図された設計
  （PITR = 短期の巻き戻し / AWS Backup = 長期保管・DR）

---

## 参考

- [DynamoDB のバックアップと復元](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BackupRestore.html)
- [Point-in-time recovery (PITR)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html)
- [Restoring a backup of a DynamoDB table from AWS Backup](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Restore.TutorialAWS.html)
- [Restore a Amazon DynamoDB table (AWS Backup)](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-dynamodb.html)
- [Usage note differences between on-demand backups managed by AWS Backup and DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/UsageNotesAWS.html)
- [AWS Backup: Lifecycle and storage tiers](https://docs.aws.amazon.com/aws-backup/latest/devguide/plan-options-and-configuration.html)
