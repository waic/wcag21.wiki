不足あれば、必要に応じて追記してください…

OmegaTでの手順をまとめる時間なんてなかったので、diffツールを使っての作業概略を記しておきます。

## 1. Techniques for WCAG 2.0とTechniques for WCAG 2.1の差分を取る

[HTML Diff service](https://services.w3.org/htmldiff)等を用いて、差分を取得します。

例：WCAG 2.0達成方法集で存在するG1の場合

https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FTR%2FWCAG20-TECHS%2FG1.html&doc2=https%3A%2F%2Fw3c.github.io%2Fwcag%2Ftechniques%2Fgeneral%2FG1

差分がない箇所はWCAG 2.0達成方法集から複写してください。（少なくともImportant Information about Techniquesのセクションは、WCAG 2.0達成方法集になく、WCAG 2.1達成方法集から新規に作成するものであっても、バージョン番号さえ変えればそのまま流用できます。）

オリジナルの2019年10月1日版は、[0a32c3b](https://github.com/w3c/wcag/tree/0a32c3b5411db477945ce4fcb0632af294bef3f9/techniques)から参照できます。

## 2. 新規文章、大幅に変更箇所の翻訳を行う

任意のツールの力を借りつつ、翻訳を行います。翻訳ガイドライン等の確認をお忘れなく。

### Techniquesの独自ルール（2019年11月ミーティング確認）

#### `<ul id="navigation">`部分について

- `title`属性の値はママとします。要素の内容は翻訳します。
    - 実例としては[PR #323](https://github.com/waic/wcag21/pull/323/files)のような形になっていればよいです

#### リンクURLについて

- WCAG 2.1（本体）へのリンクは https://waic.jp/docs/WCAG21/ に置換します
- Understanding WCAG 2.1へのリンクは、作業時点でwaic.jpで公開されていないので、そのママとします
    - あとで一括置換します。
- Techniques for WCAG 2.1内のリンクは、相対リンクにします。
    - 非常に面倒なことに、WCAG 2.0達成方法集とは異なるディレクトリ構造になっています。例えばARIA1とG1だと
       - ARIA1: https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA1
       - G1: https://www.w3.org/WAI/WCAG21/Techniques/general/G1
    - …というURLで、例えば、G1からG4へリンクする場合は`href="G4"`でよいですが、G1からARIA1にリンクする場合は、`href="../aria/ARIA1"`とする必要があります。

## 3. Pull Requestをする

ブランチ`techniques-20191001`にPull Requestを行い、レビュワーは@momdoに向けてください。

レビューコメントを受け取ったら、指摘に基づいて修正をするか、指摘への反論を書いてください。

（翻訳と翻訳作業に付随するあれやこれやの質問は随時、GitHubやSlack等で受け付けています）

レビュワーがOKと判断したら、@momdoか@bakeraがマージします。