# GitHub Pages デプロイ手順

以下のコマンドを順番に実行してください。

## 1. Gitリポジトリの初期化

```bash
cd /Users/kitaguchiyuuma/PhpstormProjects/WebSaku2
git init
```

## 2. ファイルをステージング

```bash
git add .
```

## 3. 初回コミット

```bash
git commit -m "Initial commit: WebSaku website"
```

## 4. リモートリポジトリの追加

```bash
git remote add origin https://github.com/north25mouth/WebSaku2.git
```

## 5. ブランチ名をmainに変更

```bash
git branch -M main
```

## 6. GitHubにプッシュ

```bash
git push -u origin main
```

## 7. GitHub Pagesの設定

1. GitHubリポジトリ（https://github.com/north25mouth/WebSaku2）にアクセス
2. 「Settings」タブをクリック
3. 左メニューから「Pages」を選択
4. 「Source」セクションで「Deploy from a branch」を選択
5. 「Branch」で「main」を選択し、「/ (root)」を選択
6. 「Save」をクリック

## 8. サイトの確認

数分後、以下のURLでサイトが公開されます：
https://north25mouth.github.io/WebSaku2/

---

**注意**: 初回のプッシュ時、GitHubの認証が必要な場合があります。
Personal Access Tokenを使用する場合は、以下のように設定してください：

```bash
git remote set-url origin https://[YOUR_TOKEN]@github.com/north25mouth/WebSaku2.git
```
