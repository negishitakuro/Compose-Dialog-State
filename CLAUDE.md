# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリでコードを扱う際のガイダンスを提供します。

## 言語設定

**重要**: このリポジトリでのすべてのやり取りは日本語で応答してください。これには説明、エラーメッセージ、リクエストされた場合のコードコメント、一般的なコミュニケーションが含まれます。

## プロジェクト概要

これは「Compose-Dialog-State」という名前のAndroidアプリケーションプロジェクトで、Kotlinで構築され、従来のAndroid Viewシステムを使用しています（名前にもかかわらずJetpack Composeではありません）。このプロジェクトは最小限の実装を持つ基本的なAndroidアプリテンプレートのようです。

## ビルドシステム

- **ビルドツール**: Gradle with Kotlin DSL
- **Android Gradle Plugin**: 8.10.0
- **Kotlinバージョン**: 2.0.21
- **ターゲットSDK**: 35
- **最小SDK**: 28
- **Javaバージョン**: 11

## 共通コマンド

```bash
# プロジェクトをビルド
./gradlew build

# ユニットテストを実行
./gradlew test

# Instrumentedテストを実行
./gradlew connectedAndroidTest

# クリーンビルド
./gradlew clean

# 接続されたデバイスにデバッグAPKをインストール
./gradlew installDebug

# 署名済みリリースAPKを生成
./gradlew assembleRelease
```

## プロジェクト構造

- `app/src/main/java/com/negishitakuro/compose_dialog_state/` - メインアプリケーションコード
- `app/src/test/` - ユニットテスト
- `app/src/androidTest/` - Instrumentedテスト
- `gradle/libs.versions.toml` - 依存関係管理用のバージョンカタログ

## アーキテクチャメモ

- 従来のAndroid Viewシステムを使用するシングルアクティビティアプリケーション
- エッジ・ツー・エッジ表示のAppCompatActivityを使用
- `res/`ディレクトリにリソースを持つ標準的なAndroidプロジェクト構造
- カスタムアーキテクチャパターンはまだ実装されていない - 基本的なAndroidアプリ構造に従う

## 依存関係

プロジェクトは標準的なAndroidライブラリを使用：
- AndroidX Core KTX
- AppCompat
- Material Design Components
- ConstraintLayout
- テスト用JUnit
- UIテスト用Espresso

## 開発メモ

- 名前空間: `com.negishitakuro.compose_dialog_state`
- アプリケーションID: `com.negishitakuro.compose_dialog_state`
- Kotlinコードスタイル: 公式
- AndroidXライブラリを使用
- デバッグビルドでProGuardは無効