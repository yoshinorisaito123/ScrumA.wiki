* Pipeline
Issueの実行フロー

* Request - 依頼
Issue起票時はここに投入される。(指定すればIssued,In Progressにも設定可能) 実行するかどうか未定のものも含まれる。

* Issued - 実行予定
実行されることが決まった、対応待ちのIssueを投入する。 優先順位が高い場合を除き、基本的には新規Issueは最後尾に投入する。

* In Progress - 仕掛中
同様の作業を平行して行っている場合を除き、原則的に1担当者につき1つのIssueが含まれる。 複数のIssueのうち実際に作業中のものには、別途 WIP(作業中) ラベルをつけておく

* Closed
完了したIssue。
コミット時にclose ＃○○(Issue番号)をコミットメッセージに含めてプッシュした場合、自動的にCloseされる。 その他のcloseするコメント https://qiita.com/maeda_t/items/d9ef98bf651bd491b16d
後述のMilestone、Estimateを設定したIssueがcloseされると、バーンダウンチャートが更新される

* Epic
ある機能を実現するために必要な、いくつかのIssueをまとめたもの

* Milestone
スプリントの終了日(納期)
各Issueに後述のEstimateとセットで登録することで、バーンダウンチャート等で進捗をグラフ化出来る

* Estimate
Issueの完了までにかかる見積りポイント 通常はストーリー(全Issue)中の相対的な割合を設定しますが、テスト的に日数で設定しています。