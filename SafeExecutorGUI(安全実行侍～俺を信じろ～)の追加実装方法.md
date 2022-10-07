## 概要

SafeExecutorGUIの画面は主に3つのPanelから構成されています．

| Panel | 機能 |
| --- | --- |
| panelTargetSelect | 対象とする実行ファイルを選択 |
| panelCheckbox | 実行に制限をかける項目と安全実行侍のモード選択 |
| panelOutput | 標準出力，標準エラー出力を表示 |

## SafeExecutorGUI（愛称：安全実行侍）の存在意義

安全実行侍はCUIバージョンのSafeExecutorと同等の機能を視覚的に操作しやすい形で提供します．

## 各パネル内に実装されている機能の説明

ウィンドウ上に表示される主なGUIオブジェクトに関してパネルごとに分けて説明します．

![wiki_GUI](https://user-images.githubusercontent.com/94516176/194234420-e317320b-f235-41a7-9470-848a12a40c91.png)

### A) panelTargetSelect

- (1) FileSelectTextBox
    - 対象とする実行ファイルのパスを表示します
- (2) ArgTextBox
    - 対象とする実行ファイルの実行につける引数を入力します
- (3) FileSelectBtn
    - エクスプローラを表示し，対象とする実行ファイルを選択できます
    - 選択したファイルのパスがFileSelectTextBoxに表示されます
- (4) ExecBtn
    - 背後でSafeExecutor.exeを実行します
    - CUI上の第三引数（対象とする実行ファイル）はFileSelectTextBoxに表示されているパスに対応するためFileSelectTextBoxに表示されている文字列がSafeExecutor.exeに引数として渡されます
    - 実行ボタンを押すと同時に，モード選択により選ばれたモードの番号がmode.txtに，チェックボックスでの選択状況がrules.csvに書き込まれます
    - [mode.txt](https://github.com/MachineHunter/SafeExecute/blob/master/rules/mode.txt)と[rules.csv](https://github.com/MachineHunter/SafeExecute/blob/master/rules/rules.csv)の内容が同時に読み込まれてその条件のもとでSafeExecutor.exeが実行されます

### B) panelCheckbox

- [モード選択]
    - (5) comboBox
        - 0 : 通常モード
        - 1 : エラー表示モード
        - 2 : インタラクティブモード
    - 実行ボタンを押すと同時に選択したモードに対応する番号(0,1,2)が[mode.txt](https://github.com/MachineHunter/SafeExecute/blob/master/rules/mode.txt)に書き込まれます
- [実行に制限をかける項目]
    - 制限をかけるwindowsAPIをタイプ別にグルーピングし，親チェックボックスを設けています
    - 親チェックボックスがチェックされるとその子チェックボックスは一括でチェックされます
    - 各小チェックボックスでは「表示されている日本語の説明」とそれに対応するWindowsAPIが結びついています
    - 表示される説明文とWindowsAPI名の対応は辞書形式で登録します
    - [ApiDict.h](https://github.com/MachineHunter/SafeExecute/blob/master/SafeExecutorGUI/ApiDict.h)に辞書を登録，[MainWindow.h](https://github.com/MachineHunter/SafeExecute/blob/master/SafeExecutorGUI/MainWindow.h)でコードを実装します

### C) panelOutput

- 標準出力
    - CUI画面上の標準出力がリダイレクトされて表示されます
- 標準エラー出力
    - CUI画面上の標準エラー出力がリダイレクトされて表示されます

## 追加の実装に向けて

### GUIオブジェクトの新規追加

- テキストボックスやボタンなどのGUIオブジェクトの追加はMainWindow.h[デザイン]でオブジェクトをGUI操作により配置，プロパティを編集することで可能です
- 設置したGUIオブジェクトに加えられた操作（クリックされた，チェックされた）に対してバックエンドで処理する事柄は[MainWindow.h](https://github.com/MachineHunter/SafeExecute/blob/master/SafeExecutorGUI/MainWindow.h)で実装されています

### 実行に制限をかける項目の追加

実行に制限をかける項目は必ず対応するWindowsAPIが存在するため，検知できるWindowsAPIが増えるごとにGUIでも追記する必要があります．

- 各チェックボックスはMainWindow.h[デザイン]で編集可能なGUIオブジェクトではなく，[MainWindow.h](https://github.com/MachineHunter/SafeExecute/blob/master/SafeExecutorGUI/MainWindow.h)のコードで記述されています
- GUIのチェックボックスを作る操作は[MainWindow.h](https://github.com/MachineHunter/SafeExecute/blob/master/SafeExecutorGUI/MainWindow.h)のMainWindow(void)内に実装します
- ApiDict.hでチェックボックスに表記する説明文と対応するWindowsAPIを辞書にして登録します