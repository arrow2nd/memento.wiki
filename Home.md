# memento 取扱説明書

## 📝 これなに？

![Frame 19](https://github.com/user-attachments/assets/f3ae812f-6e41-4d29-af61-cd5483c66249)

## 🧰 機能について

### 写真をワールド毎に整理
- `写真のフォルダ/YYYY-MM/[ワールド名]/` 以下に写真を移動します。

### JPEG変換 & 撮影日時埋め込み
- 「JPEGに変換」にチェックを入っている場合のみ、撮影日時を埋め込みます。
  - ![Group 10](https://github.com/user-attachments/assets/a6fc50a4-e287-4bbe-93ac-ecd42f7dd1e3)
  - マルチレイヤーモードで撮影した場合、背景とアバターの写真はPNGのままになります。
- チェックを外すとPNGのままで、ファイルの移動のみを行います。

## 🏃 実行するには

ダウンロードした zip ファイルを展開して、中にある exe ファイルをなんか良いところに配置してください。

アイコンをダブルクリックで起動できます。

> [自動起動について](#パソコン起動時に自動で起動させたい) も合わせてご参照ください！

### なんか怖そうなやつでた

![image](https://github.com/user-attachments/assets/c267bcf3-52d2-4e73-bfeb-b8528bd09244)

「詳細情報」をクリックすると実行ボタンが出てきます。
「実行」をクリックすることで起動できます。

> [!CAUTION]
> 悪意のあるプログラムではありませんが、実行は自己責任でお願いします。

![image](https://github.com/user-attachments/assets/3892b0f8-c5ea-4674-9bce-6bded733253f)

## 🆙 アップデートするには
はじめに起動中の memento を終了しておきます。

![Group 11](https://github.com/user-attachments/assets/baded189-8cff-437e-8c88-e408c68e0779)

ダウンロードした zip を展開し、中身の exe ファイルを旧バージョンの exe ファイルを置いていた場所に移動します。

![Group 12](https://github.com/user-attachments/assets/07f3217c-8e06-4547-a971-541f920b2346)

上書き確認が出るはずなので、上書きしちゃいます。

![Group 13](https://github.com/user-attachments/assets/84b8c92a-57ab-4066-83c4-d0b97740acc6)

このまま VRChat をする場合は、上書き後の exe ファイルをダブルクリックして起動してあげてください。

再起動すれば自動で最新バージョンの memento が起動します。

## ❓ こまったときは
### 写真フォルダの設定がわからん

OneDriveで同期している場合などは、起動時にこんなダイアログが出ることがあります。

![image](https://github.com/user-attachments/assets/077374c2-3c26-42c5-a3c6-f39bee75eb7d)


その場合は、「OK」を押したら表示される選択画面で VRChat の写真が保存されているフォルダを選択してください。

> [!IMPORTANT]  
> 「2025-04」みたいな日付のフォルダではなく、その1つ上のフォルダ (たぶん「VRChat」って名前のはず) を選んでください。

![image](https://github.com/user-attachments/assets/3cd9db77-8340-46c5-bedf-3e501fcba13b)

### パソコン起動時に自動で起動させたい

なんか良い感じのところに memento の exe ファイルを置いて、ダブルクリックで起動します。

タスクトレイからアイコンを探してクリック、`設定 > 自動起動` にチェックを入れます。

![Group 15](https://github.com/user-attachments/assets/0f77a57f-0e90-496c-a202-773613c262be)

これで完了です！

> [!IMPORTANT]  
> なんか良い感じのところに置いた memento の exe ファイルは削除しないでください！

### 「既に起動しています！」ってエラーが出る

![スクリーンショット](https://github.com/user-attachments/assets/114bfccd-e36f-468f-9f9c-e13a3a450344)

まず、タスクトレイに memento がいないか確認してみてください。

![Group 14](https://github.com/user-attachments/assets/f27d02d6-87b1-4f62-896b-ab3d43b7b060)

いたら既に起動しているので、「OK」で消しちゃっていいやつです。

#### いない……
`Windowsキー + R` を押してファイル名を指定して実行を開きます。 入力欄に以下を入力してEnterを押してください。

```
%userprofile%\AppData\Roaming\memento
```

するとエクスプローラが開くので、`memento.lock` というファイルを削除します。

![スクリーンショット](https://github.com/user-attachments/assets/aee48c29-b30e-4a57-ba0e-f4a83da27e92)

これで PC を再起動するか、手動で memento の exe ファイルをダブルクリックしてみてください。
きっと起動するはずです。
