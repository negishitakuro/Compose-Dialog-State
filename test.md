Compose Dialog State - 要件定義書
プロジェクト概要
Jetpack ComposeにおけるDialogの状態管理を簡単にするOSSライブラリの開発
目的
Android Compose開発において、以下の課題を解決する：

複数Dialogのスタック管理が煩雑
ViewModelとの統合が複雑
型安全でない結果の受け渡し
繰り返しのboilerplateコード

ターゲットユーザー

Android Compose開発者
Dialogの状態管理に課題を感じている開発者
ViewModelアーキテクチャを採用している開発者
シンプルで保守しやすいコードを書きたい開発者

主要要件
機能要件
1. 複数Dialogのスタック管理

 複数のDialogを順番に表示できる
 Dialogのスタック状態を自動管理する
 Back buttonで最新のDialogから順に閉じる
 任意のDialogを個別に閉じることができる
 すべてのDialogを一度に閉じることができる

2. ViewModelとの統合

 ViewModelから簡単にDialogを制御できる
 Compose関数内からも同じAPIで制御できる
 状態の一元管理が可能
 リコンポーズを最小限に抑える

3. 型安全な結果管理

 Dialog結果の型を事前に定義できる
 コンパイル時に型チェックが可能
 null安全な結果の受け渡し
 複雑な結果オブジェクトにも対応

4. シンプルで簡潔なAPI

 学習コストが低い
 boilerplateコードを最小限に抑える
 直感的な命名と構造
 ワンライナーでの基本操作

非機能要件
パフォーマンス

 軽量なライブラリサイズ
 最小限のメモリ使用量
 不要なリコンポーズを防ぐ

保守性

 テストしやすい設計
 拡張しやすい構造
 明確な責任分離

互換性

 Compose BOM最新版に対応
 Android API Level 21以上
 ViewModelライブラリとの互換性

理想的な使用例
ViewModel使用パターン
kotlinclass MyViewModel : ViewModel() {
    private val _dialogState = DialogState()
    val dialogState: DialogState = _dialogState
    
    fun showDeleteConfirm(itemId: String) {
        _dialogState.show<Boolean> { dismiss ->
            ConfirmDialog(
                title = "Delete Item",
                onConfirm = { dismiss(true) },
                onCancel = { dismiss(false) }
            )
        }.onResult { confirmed ->
            if (confirmed) deleteItem(itemId)
        }
    }
}

@Composable
fun MyScreen(viewModel: MyViewModel = viewModel()) {
    Button(onClick = { viewModel.showDeleteConfirm("item123") }) {
        Text("Delete")
    }
    DialogHost(viewModel.dialogState)
}
Compose-only使用パターン
kotlin@Composable
fun MyScreen() {
    val dialogState = rememberDialogState()
    
    Button(onClick = {
        dialogState.show<String?> { dismiss ->
            TextInputDialog(onResult = dismiss)
        }.onResult { result ->
            result?.let { processInput(it) }
        }
    }) {
        Text("Input")
    }
    
    DialogHost(dialogState)
}
