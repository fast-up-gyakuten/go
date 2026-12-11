# 固定入口URL 台帳（go 転送ハブ）

各GASウェブアプリは「固定の入口URL（ここの転送ページ）」経由で配布する。
GAS側のURLが変わっても（200バージョン上限・移行等）、**この転送ページの行き先を書き換えるだけ**で、
配布済みの入口URLは一切変えなくてよい。

| 用途 | 固定の入口URL（配布用・不変） | 現在の転送先（GAS exec・可変） |
|------|------------------------------|-------------------------------|
| 人事 工程ナビ（管理者） | https://fast-up-gyakuten.github.io/go/jinji | AKfycbzvTa3Z… /exec（新プロジェクト 1HYWXCdx5M…・2026-12-11移行） |
| 研修生ページ | https://fast-up-gyakuten.github.io/go/kenshu | AKfycbzvTa3Z… /exec?page=student（新プロジェクト・2026-12-11移行） |
| アルバイト共有・研修工程トラッカー | https://fast-up-gyakuten.github.io/go/baito | AKfycbyjoUgTA… /exec |
| （未特定・要リネーム） | https://fast-up-gyakuten.github.io/go/app1 | AKfycbxqIKAo… /exec |

## 行き先を変える手順（GAS URLが変わったとき）
1. このリポジトリ `fast-up-gyakuten/go` の `<name>/index.html` を開く
2. `<meta http-equiv="refresh" ...url=...>` と `<script>` 内の `var t='...'` の2箇所を新URLに書き換え
3. commit & push（GitHub Pagesに自動反映）。入口URLは不変。

## 注意
- GASの公開Webアプリは **1プロジェクト200バージョン上限**（削除不可）。上限に達したら新プロジェクトへ移行し、ここの転送先だけ差し替える。
- 転送はフルリダイレクト（iframeではない）なのでGAS側のログインは保持される。
