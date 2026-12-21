# DeskKit（旧 WindowTiler）

macOS向けのメニューバー常駐アプリ（Apple Silicon・macOS 13以降）。Dock には表示されない。

- ウィンドウ配置：ショートカットで左右上下の半分・最大化・1/3・2/3に配置、元に戻す。並べた2つのウィンドウの境界をドラッグすると、もう片方が追従してリサイズ。画面端へのドラッグでスナップ
- ランチャー：⌘Space で開き、アプリの検索・計算・Web検索。登録したキーでアプリを直接開く（⌘Space が Spotlight などと重なるときは、メニューバーの DeskKit メニューからも開ける）
- スクロールの反転：マウスとトラックパッドで、縦・横の向きを別々に反転（最初はオフ）

## インストール

[最新のRelease](https://github.com/meic0der/window-tiler-releases/releases/latest) から `DeskKit-mac-arm64.zip` をダウンロードして展開し、`DeskKit.app` をApplicationsフォルダへ移動して起動する。
初回はシステム設定の「プライバシーとセキュリティ」→「アクセシビリティ」でDeskKitを許可する。

既定のウィンドウ配置のキーはRectangleと同じ。Rectangleを使っている場合は終了してから使う。スクロール反転を使うときは、ほかのスクロール反転アプリも終了する。

## 更新

メニューバーのDeskKitメニューから「アップデートを確認…」を選ぶ（0.4.0以前は WindowTiler メニュー）。`appcast.xml` は更新機能用なので手動ダウンロード不要。

Apple Developer ID署名・Apple公証済み。
