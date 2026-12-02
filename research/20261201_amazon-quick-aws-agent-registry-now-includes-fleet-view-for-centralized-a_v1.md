---
id: 20261201_amazon-quick-aws-agent-registry-now-includes-fleet-view-for-centralized-a_v1
itemIds:
  - aws-agent-registry-now-includes-fleet-vi-b46931a2
agent: claude-code
templateId: default
createdAt: 2026-12-02T21:13:00.000Z
updatedAt: null
reviewedAt: 2026-12-02T21:14:29.000Z
reviewedBy: claude-code
---

# AWS Agent Registry now includes fleet view for centralized agent governance

## 要約

AWS Agent Registry に、組織横断で稼働中の全エージェントを 1 画面で可視化・制御する "fleet view" 機能が追加された（2026-12-01）。これまで AgentCore runtime / gateway だけに限定されていた自動発見の対象が、**Amazon Quick** / Amazon EKS / AWS DevOps Agent にも拡大した。Amazon Quick 単独の新機能ではなく、Quick で稼働する agent が Registry の統合 governance 経路（リスク判定、1 クリック隔離、discovery policy）に乗ることが主眼。Amazon Quick 管理者・プラットフォームチームにとっては、既存 Quick agent の棚卸し・承認フローに AWS Agent Registry を参照できるようになる integration announcement である。

## 詳細

- **何が新しくなったか**
  - AWS Agent Registry の fleet view がすべての対応 Region で GA。platform admin は組織内で動くすべての agent を単一ビューで確認でき、各 agent にリスクシグナル・ワンクリック隔離・discovery policy を適用できる。
  - 自動発見の対象ソースが拡大した。従来は Bedrock AgentCore runtime と AgentCore gateway のみだったが、fleet view で以下が追加された:
    - **Amazon Quick 上の agent**
    - Amazon EKS 上の agent（deployment に予約ラベルを付与して宣言する方式）
    - AWS DevOps Agent 上の agent
  - AWS Continuum との integration により、Amazon EKS 上の **shadow agent**（agent 的に振る舞うが Registry 未登録のワークロード）を検出できる（preview）。
  - 各 agent のレコードに、AWS IAM Workload Identity 由来の workload identity（preview）、および cost / usage 情報（preview）が並記される。
  - ガバナンス操作として、(a) 組織独自のリスクデータを agent レコードに追記して承認ワークフローに組み込む、(b) 挙動不審な AgentCore Runtime agent を 1 クリック / API で隔離（既存セッション終了・新規セッションブロック・reinstate で復帰）、(c) discovery policy で「どのチームがどの agent を見つけられるか」を制御、が提供される。

- **既存ワークフロー（Amazon Quick 観点）への影響**
  - Amazon Quick 上で動かしている agent が、これまで AgentCore / gateway の agent と別個に扱われていた場合、fleet view に統合された後は Registry 側の一覧・ポリシー・隔離操作の対象になる。Quick agent を監査・検疫する独自の運用があれば、Registry のポリシーと二重管理にならないか確認が必要。
  - discovery policy による可視性制御が入るため、「Quick agent を検索できるチーム」の既定が変わる可能性がある（本発表では既定値や移行挙動は明示されていない）。
  - Quick agent の cost / usage が Registry から参照できるようになるが、Quick 側の billing 画面との整合（単価・粒度）は本発表では確認できない。preview 段階であることに留意。
  - 隔離（quarantine）のワンクリック / API 操作は本発表時点では **AgentCore Runtime agent** に限って明記されている。Quick agent に同等の隔離 API が適用されるか、本発表のテキストからは不明。Quick agent は「発見・ガバナンス対象」にはなったが、ランタイム側の隔離 API までカバーされたとは読めない。

- **位置づけと留意点**
  - 本件は Amazon Quick 単独のサービス更新ではなく、AWS Agent Registry（AgentCore 系の governance plane）が Quick を「ガバナンス対象のワークロード」として取り込んだという integration。Quick プロダクトそのものの API / 料金 / UI が変わる発表ではない。
  - Amazon Quick がキーワードマッチしたのは summary 本文のみ（タイトル非含有）。したがって Quick 利用者にとって最も関心が高いのは、Quick agent が「見られる側」になった点と、既存の Quick admin 権限で見えていた範囲と Registry 権限で見える範囲の差分。
  - 発表自体は preview 機能（workload identity / cost-usage / EKS shadow agent 検出）を複数含む混成アナウンスであり、GA 部分（fleet view 本体）と preview 部分の切り分けを公式ドキュメント側で確認するのが望ましい。

- **関連リソース**
  - AWS Agent Registry documentation: `https://docs.aws.amazon.com/agent-registry/`
  - AgentCore documentation: `https://docs.aws.amazon.com/bedrock-agentcore/`
  - AgentCore 対応 Region 一覧: `https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html`
  - AgentCore pricing: `https://aws.amazon.com/bedrock/agentcore/pricing/`

## 出典

- 原文: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/
- 関連: https://docs.aws.amazon.com/agent-registry/
- 関連: https://docs.aws.amazon.com/bedrock-agentcore/
- 関連: https://aws.amazon.com/bedrock/agentcore/pricing/

## レビュー (claude-code, 2026-12-02T21:14:29.000Z)

### 事実関係

- タイトル・発表日・summary からの引用（fleet view GA、AgentCore runtime/gateway の自動発見対象拡大、Amazon Quick / Amazon EKS / AWS DevOps Agent への拡張、AWS Continuum 連携による shadow agent 検出 preview、IAM Workload Identity と cost/usage の preview 位置付け、quarantine API が AgentCore Runtime agent 向けである点）は原文と整合している。
- 本件が Amazon Quick 単独の機能リリースではなく、Agent Registry 側が Quick をガバナンス対象として取り込んだ integration announcement であるという位置付けも、キーワードマッチが summary のみ（title 非含有）である事実と整合する。

### 抜け

- "risk signals" の具体的な中身（例: Registry 内蔵のシグナル項目と、組織独自のリスクデータとの関係）が未言及。原文も詳細を開示していないが、「Registry 標準のリスク判定が何に基づくか不明」である旨を一次情報の限界として明記するとより親切。
- approval workflow の発火条件 / 既存 IAM・SCM 承認との棲み分けが未言及。読者が Quick agent を本番化する際の判断材料になるため、原文に記載がない旨を補足しておくと good。
- 料金条件（fleet view 自体が AgentCore pricing の既存課金範囲内か、別建てか）が未整理。AgentCore pricing URL を関連リソースに置くに留まり、本発表のテキストに料金区分の記述がないことを本文でも示すほうが読者の誤解を防げる。

### 憶測 / 主観の混入

- 「既定値や移行挙動は明示されていない」「preview 段階であることに留意」「本発表のテキストからは不明」など、原文に書かれていない部分は明確に不明と断っており、憶測混入は見当たらない。
- 「Quick 側の billing 画面との整合（単価・粒度）は本発表では確認できない」も推測ではなく、確認不能である旨を明示している点で許容範囲。

### 出典の妥当性

- 原文 URL（aws.amazon.com の What's New）は一次情報として妥当。
- 関連リソースの `docs.aws.amazon.com/agent-registry/` および AgentCore 対応 Region 一覧 / AgentCore pricing は、いずれも原文 summary の `<a href=...>` から取り出した公式 URL であり、二次情報ではない。原文に記載されていない独自の推測 URL は含まれていない。
- `https://docs.aws.amazon.com/agent-registry/` は本ネットワーク環境（sources allowlist 範囲）では到達確認していない点だけ留意。実在性は原文の anchor から辿れるため問題は小さい。
