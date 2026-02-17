### コミットキャンセルしたらファイル消しちゃった😭の復旧方法
```
git reflog
```
#### そのコミットの内容を確認
```
git show e866754:gemini.md
```

#### 内容が表示されたら、ファイルに書き戻す
```
git show e866754:gemini.md > gemini.md
```
---

### 特定のファイルを監視対象から外す
```
git update-index --assume-unchanged path/to/file
```
#### 元に戻す
```
git update-index --no-assume-unchanged path/to/file
```
#### 現在assume-unchangedになっているファイル一覧
```
git ls-files -v | grep '^h'
```

---

### ネストされたリポジトリの操作

#### 別の場所にあるリポジトリをpullする
```
git -C /path/to/repository pull
```

**説明：**
- `-C` オプションで指定したパスに移動してからコマンドを実行
- `cd /path/to/repository && git pull` と同じ効果
- 現在いるディレクトリを変えずに、別リポジトリを操作できる

#### サブモジュールかどうか確認する
```
cat .gitmodules
```

**判定：**
- ファイルが存在する → サブモジュールとして登録されている
- ファイルが存在しない → ネストされた独立リポジトリ