# e-tanインフラ運用について

## 使用ツール
- AWS Elastic Beanstalk

### 使用プラットフォーム
- Ruby2.6(with Puma)

### デプロイ方法
- productionブランチを更新するとAWS CodePipelineが動き、デプロイしてくれる。また、SNS、Chatbotを使用してグループslackに通知が飛ぶ。

### DB
Amazon RDSを採用（MySQL）データは極力保存したくない。

### インスタンスタイプ
- EC2,RDS共にt2.microで様子見、cpu使用率などをメトリクス監視して、無理そうだったらスケールアップを検討。




## 選定理由
beanstalkは自動でロードバランサー、ウェブサーバーの設置を行うので開発に集中しやすかった。
また、多言語で一度経験があったため、比較的時間がかからないと判断したため。 比較対象には、ECS、Fargateなどを検討したが、時間、技術、費用を加味するとbeanstalkの方が現実的であった。

今後の展望として、beanstalkのプラットフォームをrubyではなくDockerにすることも視野に入れる。