# e-tanインフラ運用について
## 使用ツール
- AWS Elastic Beanstalk
### 使用プラットフォーム
- Ruby2.6(with Puma)
### デプロイ方法
- productionブランチを更新するとAWS CodePipelineが動き、デプロイしてくれる。また、SNS、Chatbotを使用してグループslackに通知が飛ぶ。

 