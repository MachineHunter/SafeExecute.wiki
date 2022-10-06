(編集中)ここではどのようにcontributeしていくかを説明します。

## 注意点
- masterとは別のブランチを作成して開発をし、プルリクエストを送ってください。
- [hook.cpp](https://github.com/MachineHunter/SafeExecute/blob/d40f11a92f0347c8b89b56d7b4de92371e7f179a/SafeExecute/hook.cpp)**のみを**編集してください。
- WindowsAPIの詳細については[Microsoftのサイト](https://learn.microsoft.com/ja-jp/windows/win32/apiindex/windows-api-list)等を参考にしてください。

## 1. WindowsAPIの関数型の定義
- `// 1: WindowsAPIの関数型の定義`というコメントの下部に追加したいWindowsAPIの関数型定義を追加します。


## 2. フック関数の用意
- `// 2: フック関数の用意（ココに悪性処理検出のロジックを書く）`というコメントの下部にWindowsAPIをフックする関数を追加します。

## 3. フックする全てのWindowsAPIのリスト
- `// 3: フックする全てのWindowsAPIのリスト`というコメントの下部に今回追加実装したWindowsAPIをリストに追加します。
