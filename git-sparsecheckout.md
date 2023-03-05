## SPARSE CHECKOUT

https://git-scm.com/docs/git-read-tree#_sparse_checkout

リポジトリのローカルの一部ファイルを git 管理外にする。

```sh
mkdir ${REPOSITORY}
cd ${REPOSITORY}

git init
git config --local core.sparsecheckout true

cat <<'EOF' > .git/info/sparse-checkout
images
EOF

git remote add origin リポジトリ
git pull origin ${BRANCH}
git checkout ${BRANCH}
```

## 利用用途

- git status などの操作が重たいリポジトリで重い原因のディレクトリ（ローカルでは利用しない自動生成のディレクトリ）を git 管理外にした。

### 使えなかった利用用途

- `.git` 以下が重いリポジトリでストレージサイズの節約。`shallow clone` と比べてブランチ切り替えはできるが、その際は `.git` 以下を更新するため消費されるストレージサイズは変わらなかった。
