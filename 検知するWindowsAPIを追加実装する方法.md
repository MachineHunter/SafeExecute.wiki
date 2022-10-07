ここではどのようにcontributeしていくかを説明します。

## 注意点
- masterとは別のブランチを作成して開発をし、プルリクエストを送ってください。
- 開発には**VisualStudio2019**を使用しましたが、おそらく他のVersionでも動作します。
- [hook.cpp](https://github.com/MachineHunter/SafeExecute/blob/d40f11a92f0347c8b89b56d7b4de92371e7f179a/SafeExecute/hook.cpp)**のみを**編集してください。
- WindowsAPIの詳細については[Microsoftのサイト](https://learn.microsoft.com/ja-jp/windows/win32/apiindex/windows-api-list)等を参考にしてください。

## 1. WindowsAPIの関数型の定義
- `// 1: WindowsAPIの関数型の定義`というコメントの下部に追加したいWindowsAPIの関数型定義を追加します。

- Hook後に元のプロセスに戻るため、orig_<WindowsAPI名>の宣言も忘れずにお願いします。

## 2. フック関数の用意
- `// 2: フック関数の用意（ココに悪性処理検出のロジックを書く）`というコメントの下部にWindowsAPIをフックする関数を追加します。

- 関数名は<WIndowsAPI名>_Hookでお願いします。

- 関数の最初にPreHook()関数を呼び出すようお願いします。PreHook関数は本ツールのモードが0または1の時にHookしたWindowsAPIに対して即座に、またはメッセージボックスで検知内容を表示した後に、ExitProcessを実行し、モードが2の時にそのまま処理を進める関数です。PreHook関数の後にはモードが2の時、すなわちinteractiveモードの時の処理を記述してください。

## 3. WindowsAPIリストへの追加
- `// 3: フックする全てのWindowsAPIのリスト`というコメントの下部に今回追加実装したWindowsAPIをリストに追加します。

## 検知のテスト
### ビルド
ここまでで検知の実装は終了です。[SafeExecute/SafeExecute.sln](https://github.com/MachineHunter/SafeExecute/blob/d40f11a92f0347c8b89b56d7b4de92371e7f179a/SafeExecute/SafeExecute.sln)と[SafeExecutor/SafeExecutor.sln](https://github.com/MachineHunter/SafeExecute/blob/d40f11a92f0347c8b89b56d7b4de92371e7f179a/SafeExecutor/SafeExecutor.sln)をVusualStudioで開き、それぞれビルドしてください。

### サンプルプログラムの作成
今回実装したWindowsAPIを使用したテスト用の実行ファイルを作成してください。作成後、TestExcutablesに作成したC++プログラムと実行ファイルを追加してhook.cppと同じタイミングでpushしてください。作成した実行ファイルを使用して想定通りのHookがされるかを確かめてください。

注意：本ツールは**64bitのPEファイル**用なので、テスト用実行ファイルは64bitのバイナリである必要があります。そのためコンパイラは**MinGW-w64**を使用してください。