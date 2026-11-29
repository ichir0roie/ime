# ichir0roie-GIME

自作のかな入力方式「下駄路配列」を、Google 日本語入力（gime）と Mozc のローマ字テーブルで動かすためのキーマップ。
テーブルを IME に取り込むだけで動き、ほかのツールは要らない。

## 使うファイル

今使っているのは [OutPut/gimeGetaroEco.tsv](OutPut/gimeGetaroEco.tsv)。迷ったらこれを取り込む。

- 2026-11-29 に、手元の Mozc（ibus-mozc）に入っているテーブルと突き合わせて、全行が一致することを確かめた
- 出力が空の行（`LA` など）は、取り込むときに IME が捨てる。手元のテーブルの行数が少し減って見えても、動きは同じ

## IME に取り込む

1. IME のプロパティ（設定）を開く
   - Windows の Google 日本語入力: タスクバーの IME メニュー →「プロパティ」
   - Linux の Mozc: `/usr/lib/mozc/mozc_tool --mode=config_dialog`
2. 「一般」タブの「ローマ字テーブル」で「編集...」を押す
3. 「編集」→「インポート...」で [OutPut/gimeGetaroEco.tsv](OutPut/gimeGetaroEco.tsv) を選ぶ
4. 「OK」で閉じる。入力モードを切り替え直すと効く

元に戻すときは、同じ画面の「編集」→「定義済みテーブルからインポート」で「ローマ字」を選ぶ。

## 配列の仕組み

[OutPut/gimeGetaroEco.tsv](OutPut/gimeGetaroEco.tsv) は、次の 3 つのマップを順につないだもの。

| 面 | 打ち方 | 元のマップ |
| --- | --- | --- |
| 単打 | キー 1 つでよく使うかな（`a`→の、`f`→ん など） | [Maps/getaroBaseDeleteAt.tsv](Maps/getaroBaseDeleteAt.tsv) |
| 前置シフト | `k`・`d`・`l`・`s` に続けてもう 1 キー（`kd`→な、`sl`→さ など）。前置キーは中指・薬指の位置 | 同上 |
| 拗音 | Shift ＋ キー 1 つで拗音（`F`→しょ、`J`→しゅ など）。よく出る順に打ちやすいキーへ割り当て | [Maps/getaroShiftEcoBase.tsv](Maps/getaroShiftEcoBase.tsv) |
| 特殊 | Shift を押したまま `s`／`l` に続けてもう 1 キー（`SJ`→ひゃ、`SM`→←、`LV`→全角スペース など）。拗音の残りと記号 | [Maps/getaroSpecialShiftYou.tsv](Maps/getaroSpecialShiftYou.tsv) |

各キーにどのかなが乗っているかの一覧は [Docs/shiftView.png](Docs/shiftView.png) と [Docs/shiftEcoView.pdf](Docs/shiftEcoView.pdf) を見る。

## マップを直して作り直す

1. [Maps/](Maps/) の元のマップを直す。1 行が「キー<タブ>出力」
2. 組み合わせるマップを変えるときは、[Scripts/createGimeFromMap.py](Scripts/createGimeFromMap.py) の `gimeList` を書き換える
3. リポジトリのルートで実行する

   ```sh
   python Scripts/createGimeFromMap.py
   ```

4. 出力されたファイルを、上の手順で IME に取り込む

スクリプトは同じ中身を 2 か所に書き出す。

- `Output/gimeGetaroEco.tsv`（リポジトリ内）
- `../google ime.tsv`（リポジトリの 1 つ上。ユーザフォルダ直下に clone しておくと、取り込むときに探しやすい）

注意: スクリプトの書き出し先は `Output/` で、フォルダ名の `OutPut/` と大文字・小文字が違う。Windows ではそのまま動くが、Linux では書き出しに失敗する。

拗音面（ShiftEco）の割り当ては、[Scripts/getShiftEco.py](Scripts/getShiftEco.py) で文字の頻度とキーの打ちやすさから作った。[Data/mainTwoChars](Data/mainTwoChars) が頻度順の拗音、[Data/keyboardPriority.txt](Data/keyboardPriority.txt) がキーの優先度。実行すると `Maps/getaroShiftEco.tsv` と [OutPut/ShiftEcoView.tsv](OutPut/ShiftEcoView.tsv) を書き出す（pykakasi が要る）。今の [Maps/getaroShiftEcoBase.tsv](Maps/getaroShiftEcoBase.tsv) は、これを元に手で直したもの。

## フォルダ構成

| フォルダ | 中身 |
| --- | --- |
| [Maps/](Maps/) | 元のマップ。面ごとに分かれている |
| [OutPut/](OutPut/) | IME に取り込むテーブル（生成物） |
| [Scripts/](Scripts/) | テーブルを作るスクリプト。[Scripts/old/](Scripts/old/) は使っていない昔のもの |
| [Data/](Data/) | 割り当てを決めるのに使った文字の頻度表など |
| [Docs/](Docs/) | 配列の一覧表（画像・PDF・Excel） |

### OutPut のほかのテーブル

[OutPut/gimeGetaroEco.tsv](OutPut/gimeGetaroEco.tsv) 以外は昔のバージョンや別の環境向けで、今は使っていない。

| ファイル | 中身 |
| --- | --- |
| [gimeGetaroNormal.tsv](OutPut/gimeGetaroNormal.tsv) | Eco の前のバージョン。JIS キーボードの数字行・記号キーにも拗音と記号を載せている |
| [gimeGetaroRemote.tsv](OutPut/gimeGetaroRemote.tsv) | Normal のリモート環境向け。送れない記号キーの分は `_` で始まる綴り（`_dyu`→でゅ など）で打つ |
| [gimeGetaroQmkCustom.tsv](OutPut/gimeGetaroQmkCustom.tsv)・[gimeGetaroQmkCustomEco.tsv](OutPut/gimeGetaroQmkCustomEco.tsv) | QMK で記号キーをリマップしたキーボード向け |
| [getaroEco.tsv](OutPut/getaroEco.tsv)・[testMap.tsv](OutPut/testMap.tsv)・[gime.tsv](OutPut/gime.tsv) | Eco を作るときの試作 |

## 経緯

- 以前は AutoHotKey で、日本語入力のときだけ下駄路配列に切り替えていた。キーボード側（QMK）でリマップするとそれができなくなるので、カスタムのキーマップに合わせたテーブル（QmkCustom）を作った
- その後、拗音（ゃゅょ）の面を出てくる頻度の順に打ちやすいキーへ詰め直し、使わない行と数字行・記号キーの割り当てを消した（Eco）
