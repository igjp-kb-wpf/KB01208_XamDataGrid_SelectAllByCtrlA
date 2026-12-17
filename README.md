# XamDataGrid Ctrl + A 押下による全行選択

XamDataGrid で、Ctrl + A の押下で全レコードを選択するサンプルです。
XamDataGrid の `InputBindings` に Ctrl + A の `KeyBinding` を追加し、`ICommand` を実装した独自のコマンドを割り当てます。
コマンドは、グループ化されたレコードや子レコードも含めて、すべてのレコードの `IsSelected` を `true` にします。

詳しい解説は、KB 記事「[XamDataGrid Ctrl + A 押下による全行選択](https://kb.jp.infragistics.com/?p=1208)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataGridCustomCommands/MainWindow.xaml): `XamDataGrid.InputBindings` に、Ctrl + A の `KeyBinding` と独自コマンドを宣言しています。
- [MyKeyboardCommand.cs](XamDataGridCustomCommands/MyKeyboardCommand.cs): レコードのコレクションを再帰的にたどって、全レコードを選択する `ICommand` です。

## 実行方法

Visual Studio でソリューション `XamDataGridCustomCommands.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.0 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.v19.1`, `InfragisticsWPF4.Editors.v19.1`, `InfragisticsWPF4.DataPresenter.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
