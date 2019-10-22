Welcome to the OperationBreakingDawn wiki!
# Operation目標
　OpenStackを利用した開発環境の構成、構築、インフラ層設計、アプリケーション層設計の検証報告書を作成する。目標達成に向けphaseとしてプロセス目標を立てる。
1. Born:目標環境を具体的に決定するための勉強および運営方法の確立
1. Organize:実施することを決めてSHIFTの組織を形成
1. Operation:開発とリファクタリングと検証
1. Presence:報告資料作成　駐留の意味からも業務部門でSHIFTを正式化

## Born phase
　勉強項目別に分け、各位および対象項目別に作業を進める。
issueはhotfixやfeatureなどを除くメジャーブランチのみ。やや冗長なので、リンク付けと簡単な紹介のみ。

| issue  | 状況  | 状況詳細 | Ver. | wikiリンク |
|:------------- |:---------------:| -------------:| -------------:| -------------:|
| [closed](../issues/5)      | maintenance | リファクタリング予定 | in preparation | [02.OpenStackAnsible版Role化](./02.OpenStackAnsible版Role化) |
| [#34](../issues/34)      | develop | 認証エラー中 | in preparation | [03.Kubernetes&DockerOnOpenStack](./03.Kubernetes&DockerOnOpenStack) |
| [closed](../issues/23)      | develop | OpenStack上VMでの確認 | [1.0](../releases/tag/1.0)  |  [03.Kubernetes&DockerOnVM](./03.Kubernetes&DockerOnVM) |
| [closed](../issues/35)      | maintenance | wikiが雑なのを改善 | [1.1](../releases/tag/1.1)  |  [05.OpenStack_Sample](./05.OpenStack_Sample) |
| unissued | develop | コマンド掲載 | in preparation |  [06.AWX](./06.AWX) |
| [#40](../issues/40) | develop | 説明文記載待ち | [1.2](../releases/tag/1.2)  |  [07.ansible環境python3base](./07.ansible環境python3base) |
| [closed](../issues/47) | maintenance | 説明文記載待ち | in preparation |  [12.ActiveDIrectoryへのDomain参加](./12.ActiveDIrectoryへのDomain参加) |


## Organize phase
Bornでの動きからメンバを絞り、体制と運用を正規化する。
## Operation phase
実証検証で知識を固める。
## Presence phase
発表と業務部門へSHIFTの正式駐留を目指す。


只今お勉強中です。お勉強して全体像を掴まないと、皆さんの貴重なプライベートを無駄にしかねないので、具体的な作業は、少々お待ちを。パブリックサイト向けの自己紹介内容を考えておいてください。プライベートにするとタガが外れるので、この運営はパブリックのまま行きます。  
リポジトリの単位も考えないとダメだな。バージョンのタグと作業分野を考慮する必要がある。じゃないとブランチが混じったりして混乱する。

