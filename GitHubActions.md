### 不要と判断した場合
GithubActionsが不要と判断した場合は削除。
https://github.com/Hashimoto-Noriaki/rails_netflix_app/pull/20#issue-2353458359

### 資料
https://qiita.com/tomtang/items/bb56e206d757dca1ac8b#github-actions%E3%81%A8%E3%81%AF

https://zenn.dev/ryouzi/articles/cd6857c08e60e7

### 公式ドキュメント

https://docs.github.com/ja/actions

### メリット
新しくブランチを切って作業する時、rubocop と RSpec は通った状態でマージがベスト。
どちらも手動で実行する必要があるが、実行漏れがあってそのまま commit, push、PR作成まですると、
漏れに気づかずマージしてしまい、エラーが発生時に、どの段階で問題があったのか、わからなくなる。

CI を導入することで、これらの作業を自動で実行してくれて、問題があったら教えてくれる