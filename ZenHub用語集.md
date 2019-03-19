# Epic
機能を実現するために、必要な複数のIssueをまとめたもの。

***

# Estimate
Issueの完了までに要する見積りポイント 通常はストーリー(全Issue)中の相対的な割合を設定するが、テスト的に日数で設定する。

***

# Milestone
スプリントの終了日(納期)。各IssueにEstimateとセットで登録することで、バーンダウンチャート等で進捗をグラフ化出来る。

***

# Pipeline
Issueの実行フロー。

* Request - 依頼
Issue起票時はここに投入される。(指定すればIssued,In Progressにも設定可能) 実行するかどうか未定のものも含まれる。

* Issued - 実行予定
実行されることが決まった対応待ちのIssueを投入する。 優先順位が高い場合を除き、基本的には新規Issueは最後尾に投入する。

* In Progress - 仕掛中
同様の作業を平行して行っている場合を除き、原則的に1担当者につき1つのIssueが含まれる。 複数のIssueのうち実際に作業中のものには、別途 WIP(作業中) ラベルをつけておく

* Closed
完了したIssue。コミット時にclose ＃○○(Issue番号)をコミットメッセージに含めてプッシュした場合、自動的にCloseされる。その他のcloseするコメント 後述のMilestone、Estimateを設定したIssueがcloseされると、バーンダウンチャートが更新される
