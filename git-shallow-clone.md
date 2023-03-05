## shallow-clone

- [single-branch](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---no-single-branch)
- [depth](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---depthltdepthgt)

git clone のオプション。リポジトリを最新の歴史だけを持つ状態に clone する。
主に CI で利用する際に利用している。

```bash
git clone --recursive --single-branch --branch=develop
```

## 参考リンク

- [Git で shallow clone するときに全ブランチの最新履歴を取得する](https://zenn.dev/snowcait/articles/d44d6b2bed2e4b29ada4)