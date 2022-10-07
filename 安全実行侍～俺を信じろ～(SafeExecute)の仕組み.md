安全実行侍は、検知を実施する実行ファイルのWindowsAPIを監視することで、その実行ファイルの挙動が怪しいかどうかを判断します。
ユーザは、どのWindowsAPIの使用を制限（検知）するか選択することができ、選択した項目について、該当すれば検知が行われます。

この監視及び検知は、APIフックという手法を用いて実装されています。

以下では、以下のHello.exeを実行する例を用いて監視及び検知の方法を説明します。

```cpp
#include <windows.h>
#include <cstdio>

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {
	MessageBoxA(NULL, "Hello World!", "Info", MB_YESNO);
	return 0;
}

```

上記のプログラムは、メッセージボックス用いて文字列などを表示するだけのプログラムです。
本来は、上記で用いているMessageBoxAは、以下のようにuser32.dllから呼び出されます。

![](https://github.com/MachineHunter/SafeExecute/blob/v1.0/img/callMessageBoxA.png)


安全実行侍において、「メッセージボックスを表示する挙動」が検知対象に含まれていた場合を考えます。

このとき、Hello.exeを安全実行侍を用いて実行すると、安全実行侍はMessageBoxというWindowsAPIにAPIフックを掛けます。

以下の図はAPIフックがかかった際の動作を表しています。

![](https://github.com/MachineHunter/SafeExecute/blob/v1.0/img/callHookedMessageBoxA.png)

上図で示すように、関数呼び出しの間に、フック関数が入ります。フック関数で、呼び出されたWindowsAPIの引数などを調査し、それらに応じて悪性かを判断し、悪性であれば、モードに応じてエラー表示や実行継続確認を行った後、実行終了と判断されれば、実行終了(ExitProcess)し、悪性であるが実行継続と判断される、もしくは悪性でない場合は、元のWindowsAPI (上図ではMessageBoxA)の処理に戻されます。

以上が、仕組みの説明になります。