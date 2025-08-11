# Compose Dialog State - ライブラリ構想

## プロジェクト概要

Android ViewとJetpack Composeの両方におけるDialogの状態管理を統一的かつ簡単に行えるOSSライブラリの開発

## 目的

Android開発において、以下の課題を解決する：

- 複数Dialogのスタック管理が煩雑
- ViewModelとの統合が複雑
- 型安全でない結果の受け渡し
- 繰り返しのboilerplateコード
- Android ViewとComposeでの異なるDialog実装の統一

## ターゲットユーザー

- Android開発者（View/Compose問わず）
- Dialogの状態管理に課題を感じている開発者
- ViewModelアーキテクチャを採用している開発者
- シンプルで保守しやすいコードを書きたい開発者

## アーキテクチャ概要

```mermaid
graph TB
    A[DialogState Manager] --> B[View Adapter]
    A --> C[Compose Adapter]
    
    B --> D[Android View Dialogs]
    D --> E[AlertDialog]
    D --> F[BottomSheetDialog]
    D --> G[Custom View Dialog]
    
    C --> H[Compose Dialogs]
    H --> I[Dialog Composable]
    H --> J[BottomSheet Composable]
    H --> K[Custom Compose Dialog]
    
    A --> L[State Management]
    L --> M[Dialog Stack]
    L --> N[Result Handling]
    L --> O[Type Safety]
    
    P[ViewModel] --> A
    Q[Composable] --> A
    R[Activity/Fragment] --> A
    
    subgraph "Core Library"
        A
        L
        M
        N
        O
    end
    
    subgraph "Platform Adapters"
        B
        C
    end
```

## 主要要件

### 機能要件

#### 1. 複数Dialogのスタック管理
- 複数のDialogを順番に表示できる
- Dialogのスタック状態を自動管理する
- Back buttonで最新のDialogから順に閉じる
- 任意のDialogを個別に閉じることができる
- すべてのDialogを一度に閉じることができる

#### 2. ViewModelとの統合
- ViewModelから簡単にDialogを制御できる
- Compose関数内からも同じAPIで制御できる
- Android View（Activity/Fragment）からも同じAPIで制御できる
- 状態の一元管理が可能
- リコンポーズを最小限に抑える

#### 3. 型安全な結果管理
- Dialog結果の型を事前に定義できる
- コンパイル時に型チェックが可能
- null安全な結果の受け渡し
- 複雑な結果オブジェクトにも対応

#### 4. シンプルで簡潔なAPI
- 学習コストが低い
- boilerplateコードを最小限に抑える
- 直感的な命名と構造
- ワンライナーでの基本操作

#### 5. プラットフォーム統一性
- Android ViewとComposeで同一のAPI
- プラットフォーム固有の実装は内部で自動判定
- 段階的な移行をサポート（View→Compose）

### 非機能要件

#### パフォーマンス
- 軽量なライブラリサイズ
- 最小限のメモリ使用量
- 不要なリコンポーズを防ぐ

#### 保守性
- テストしやすい設計
- 拡張しやすい構造
- 明確な責任分離

#### 互換性
- Compose BOM最新版に対応
- Android API Level 28以上
- ViewModelライブラリとの互換性
- 従来のAndroid Viewシステムとの互換性

## 理想的な使用例

### ViewModel使用パターン（共通）

```kotlin
class MyViewModel : ViewModel() {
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
```

### Compose使用パターン

```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel = viewModel()) {
    Button(onClick = { viewModel.showDeleteConfirm("item123") }) {
        Text("Delete")
    }
    DialogHost(viewModel.dialogState)
}

@Composable
fun MyScreenStandalone() {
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
```

### Android View使用パターン

```kotlin
class MainActivity : AppCompatActivity() {
    private val viewModel: MyViewModel by viewModels()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        // DialogHostをActivityに統合
        DialogHost.setup(this, viewModel.dialogState)
        
        findViewById<Button>(R.id.deleteButton).setOnClickListener {
            viewModel.showDeleteConfirm("item123")
        }
    }
}

// Fragment使用例
class MyFragment : Fragment() {
    private val dialogState = DialogState()
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        DialogHost.setup(this, dialogState)
        
        view.findViewById<Button>(R.id.inputButton).setOnClickListener {
            dialogState.show<String?> { dismiss ->
                TextInputDialog.create(requireContext()) { result ->
                    dismiss(result)
                }
            }.onResult { result ->
                result?.let { processInput(it) }
            }
        }
    }
}
```

## 実装段階

### Phase 1: 基盤構築
- [x] 基本的なAndroidアプリケーション構造
- [ ] 共通のDialogState管理クラス設計・実装
- [ ] Android View用アダプター実装
- [ ] 基本的なダイアログコンポーネント（View版）

### Phase 2: Compose対応
- [ ] Compose用アダプター実装
- [ ] Compose用DialogHost実装
- [ ] 基本的なダイアログコンポーネント（Compose版）
- [ ] APIの統一性確保

### Phase 3: 機能拡張
- [ ] 複数ダイアログの管理機能
- [ ] 高度な型安全機能
- [ ] カスタムダイアログテンプレート
- [ ] アニメーション対応

### Phase 4: ライブラリ化
- [ ] AARファイルとしてのライブラリ化
- [ ] API設計の最適化
- [ ] ドキュメンテーションの整備
- [ ] サンプルアプリケーション（View/Compose両方）

### Phase 5: 配布・運用
- [ ] Maven Central/JitPackでの配布
- [ ] コミュニティサポート
- [ ] 継続的なメンテナンス

## 技術的な考慮事項

### プラットフォーム判定
- 実行時にComposeの利用可能性を判定
- 適切なアダプターの自動選択
- 混在環境でのサポート

### 状態管理
- ViewModelとの統合
- Configuration changeに対する耐性
- メモリリーク防止

### 型安全性
- Genericsを活用した型安全な結果処理
- コンパイル時型チェック
- null安全な設計

## ライセンス

Apache 2.0ライセンス（予定）

## 貢献方法

1. Issueでの機能要望・バグ報告
2. プルリクエストでのコード貢献
3. ドキュメンテーションの改善
4. サンプルコードの提供
5. ViewからComposeへの移行事例の共有