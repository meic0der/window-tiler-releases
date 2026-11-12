# WindowTiler

macOS向けのウィンドウ配置アプリ（Apple Silicon・macOS 13以降）。

- ショートカットでウィンドウを左右上下の半分・最大化・1/3・2/3に配置、元に戻す
- 左右（上下）に並べた2つのウィンドウの境界をドラッグすると、もう片方が追従してリサイズ
- `⌃⌥P` で前面のウィンドウと直前のウィンドウを左右に並べる
- ウィンドウをドラッグして画面端にスナップ

## インストール

[最新のRelease](https://github.com/meic0der/window-tiler-releases/releases/latest) から `WindowTiler-mac-arm64.zip` をダウンロードして展開し、`WindowTiler.app` をApplicationsフォルダへ移動して起動する。
初回はシステム設定の「プライバシーとセキュリティ」→「アクセシビリティ」でWindowTilerを許可する。

既定のショートカットはRectangleと同じ。Rectangleを使っている場合は終了してから使う。

## 更新

メニューバーのWindowTilerメニューから「アップデートを確認…」を選ぶ。`appcast.xml` は更新機能用なので手動ダウンロード不要。

Apple Developer ID署名・Apple公証済み。
