Welcome to the bsky4j wiki!

# 本家にPRを送るためのメモ

https://github.com/takke/misskey4j/wiki も参考に。

## 上流と同期する(upstream_mainブランチ)

```
$ git fetch upstream main
$ git switch upstream_main
$ git merge upstream/main
$ git push
```

## 上流にrebaseする(mainブランチ)

```
$ git switch main
$ git rebase upstream/master
```



## PRを送る

- 基本的に main ブランチで作業していく
- PR 用ブランチを作って、PR を送る
```
# main ブランチから PR 用ブランチを作る
$ git checkout -b pr_add_nullable_to_facets

# 必要なコミットだけ選ぶ(残す)
$ git rebase -i HEAD~5
...
```

- push する
```
$ git push -u origin pr_add_nullable_to_facets
```

- PRする