# Get started


## MaBeeeiOSSDK概要

- MaBeeeiOSSDKはMaBeeeをiOSから使うためのライブラリです。
- MaBeee.frameworkがそのライブラリ本体です。
- Objective-C, Swiftどちらからでも使用できます。ライブラリ本体はObjective-Cで書かれています。


## ライブラリのインポート

### フレームワークの追加

- 最も簡単な方法は、MaBeee.frameworkをプロジェクトのEmbedded Binariesにドラッグドロップして追加することです。
  - **TODO Xcodeの画像**
- 一般的なFrameworkの追加方法と同じです。Framework Search Pathsを指定して別ディレクトリに置いたりすることも可能です。

### インポート

MaBeeeSDKを使用するファイルで以下のように記述してください。

#### Objective-C

```objc:
@import MaBeeeSDK;
```

#### Swift

```swift
import MaBeeeSDK
```

## MaBeeeAppクラス

- MaBeeeAppクラスはシングルトンです、BluetoothおよびMaBeeeデバイスを管理します。








