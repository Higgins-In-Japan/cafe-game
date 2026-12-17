# ☕ Café Game / カフェゲーム

**English** | [日本語](#日本語)

A simple classroom café game for practicing English ordering. One student is the waiter and uses the screen. Everyone else is a customer and orders out loud. No typing is needed, and it runs in a web browser on a Chromebook or tablet. It is a single HTML file with no installation and no internet connection needed once it has loaded.

---

## English

### Features

- 🍔 **36 menu items** in three tabs: Food (24), Drinks (6), Desserts (6). Every item has a picture, an English name, a Japanese name, and a price.
- 🔊 The screen shows **"What would you like?"** and can read it aloud.
- 💬 Example phrases for customers, in English with Japanese support: "I'd like ___, please." / "Can I have ___?" / "How much is it?"
- 🧾 The waiter taps food to build the order, says the total ("That'll be ___ yen."), then taps the pay button.
- 📱 A QR-scan animation plays when the customer pays, followed by a receipt.
- 💴 Each customer starts with **¥1,000**, or you can turn on **No spending limit** in Settings.
- 🔁 **Next customer** and **Next waiter** buttons reset the game quickly. It also counts orders and total sales.
- 🇯🇵 A **日本語** button switches the interface hints to Japanese.
- ⚙️ **Settings:** change the café name, upload your own pay button picture, or turn the spending limit off.

### How to play

1. The waiter reads "What would you like?" aloud.
2. Customers order in English. They can also ask "How much is it?", and the waiter reads the price on the screen.
3. The waiter taps the food to add it to the order.
4. The waiter says the total: "That'll be ___ yen."
5. The waiter taps the pay button. Each customer has 1,000 yen, unless No spending limit is on.
6. Tap **Next customer**, or **Next waiter** to swap roles.

### Which file should I use?

| File | Description |
|---|---|
| `cafe-game-generic.html` | School-neutral version. Starts as "Our Café" with a generic red pay button. **Recommended for sharing.** |
| `cafe-game-hoshigaoka.html` | Version with school branding (Hoshigaoka Pay button). |
| `cafe-game.html` | Version with the Showa Pay button. |

If this repository is public, you may prefer to upload only `cafe-game-generic.html`.

### Run it on your computer

1. Download the HTML file (on GitHub, click the file, then the download icon).
2. Double-click it. It opens in your browser (Chrome is recommended).

On a Chromebook, open the **Files** app and double-click the downloaded file.

### Publish it with GitHub Pages (so students can open a link)

1. Rename the file you want to use to **`index.html`**.
2. Create a new repository on GitHub and upload `index.html` (and this README if you like).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. After a minute or two, your game is available at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`. Post this link in Google Classroom.

Test the link on a student device first, because some school networks block unfamiliar sites.

### Notes

- Settings (café name, pay button picture, spending limit) are saved **per device and browser**. If students use different Chromebooks, set them once on each one.
- Everything is in one file. Images are embedded, so it works offline after loading.
- The default pay button in the generic version looks like a QR-payment service button. It is for classroom use only. Please replace it with your own picture in Settings if you share the game publicly.
- You can edit the menu: open the HTML file in a text editor and look for the `const M=[` list. Each line is `['id','emoji','English name','Japanese name',price,'Category']`.

---

## 日本語

### 概要

英語での注文を練習する、授業用のカフェゲームです。1人が店員さんとして画面を操作し、ほかの人はお客さんとして声に出して注文します。入力は不要で、ChromebookやタブレットのWebブラウザで動きます。HTMLファイル1つだけで、インストールは不要です。一度読み込めば、インターネットがなくても使えます。

### 機能

- 🍔 **メニュー36品**（フード24・ドリンク6・デザート6）。絵・英語名・日本語名・値段つきです。
- 🔊 画面に **「What would you like?」** が表示され、音声で読み上げることもできます。
- 💬 お客さん用の英語フレーズ（日本語つき）：「I'd like ___, please.」「Can I have ___?」「How much is it?」
- 🧾 店員さんは食べ物をタップして注文を作り、合計を言ってから（「That'll be ___ yen.」）、支払いボタンをタップします。
- 📱 支払いのときにQRコードのスキャン演出が流れ、そのあとレシートが表示されます。
- 💴 お客さんは最初に **1,000円** を持っています。設定で **「お金の上限なし」** にすることもできます。
- 🔁 **「つぎのお客さん」** と **「つぎの店員さん」** ボタンですばやくリセットできます。注文数と売上も表示されます。
- 🇯🇵 **「日本語」** ボタンで、画面のヒントを日本語に切り替えられます。
- ⚙️ **設定：** お店の名前の変更、支払いボタンの画像の差し替え、お金の上限のオン・オフ。

### あそびかた

1. 店員さんは「What would you like?」と声に出して言います。
2. お客さんは英語で注文します。「How much is it?」と聞かれたら、店員さんは画面の値段を読みます。
3. 店員さんは食べ物をタップして、注文に追加します。
4. 合計を言います：「That'll be ___ yen.」
5. 支払いボタンをタップします。お客さんは1,000円を持っています（「お金の上限なし」の場合を除く）。
6. **「つぎのお客さん」**、または役割を交代する **「つぎの店員さん」** をタップします。

### どのファイルを使えばいい？

| ファイル | 説明 |
|---|---|
| `cafe-game-generic.html` | 学校名なしの汎用版。「Our Café」と赤い支払いボタンで始まります。**公開・共有にはこちらがおすすめ。** |
| `cafe-game-hoshigaoka.html` | 学校の名前入り（Hoshigaoka Pay）のボタン版。 |
| `cafe-game.html` | Showa Payのボタン版。 |

リポジトリを公開する場合は、`cafe-game-generic.html` だけをアップロードするのがおすすめです。

### パソコンで使う

1. HTMLファイルをダウンロードします（GitHubでファイルを開き、ダウンロードのアイコンをクリック）。
2. ダブルクリックで、ブラウザ（Chrome推奨）で開きます。

Chromebookの場合は、**ファイル**アプリからダウンロードしたファイルをダブルクリックしてください。

### GitHub Pagesで公開する（生徒がリンクから遊べるように）

1. 使いたいファイルの名前を **`index.html`** に変更します。
2. GitHubで新しいリポジトリを作り、`index.html`（と、必要ならこのREADME）をアップロードします。
3. **Settings → Pages** を開きます。
4. **Build and deployment** の **Source** を *Deploy from a branch* にし、**main** ブランチと **/ (root)** フォルダを選んで **Save** をクリックします。
5. 1～2分後に `https://あなたのユーザー名.github.io/リポジトリ名/` でゲームが開けます。このリンクをGoogle Classroomに投稿しましょう。

学校のネットワークによっては、見慣れないサイトがブロックされることがあります。先に生徒用の端末でリンクが開けるか確認してください。

### 注意点

- 設定（お店の名前・支払いボタンの画像・お金の上限）は、**端末とブラウザごと**に保存されます。生徒が別々のChromebookを使う場合は、それぞれで設定してください。
- すべて1つのファイルに入っていて、画像も埋め込まれています。一度読み込めばオフラインでも動きます。
- 汎用版の初期の支払いボタンは、実在するQR決済サービスのボタンに似せたものです。授業での利用を想定しています。ゲームを広く公開する場合は、設定で自分の画像に差し替えてください。
- メニューは編集できます。HTMLファイルをテキストエディタで開き、`const M=[` から始まる一覧を探してください。1行が `['id','絵文字','英語名','日本語名',値段,'カテゴリ']` の形式です。
