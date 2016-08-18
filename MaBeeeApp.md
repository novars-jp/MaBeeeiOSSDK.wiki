## コンテンツ

- 概要
- [インスタンスの取得](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/MaBeeeApp#%E3%82%A4%E3%83%B3%E3%82%B9%E3%82%BF%E3%83%B3%E3%82%B9%E3%81%AE%E5%8F%96%E5%BE%97)
- iOSデバイスのBluetoothの状態取得
- MaBeeeのスキャン
- MaBeeeへの接続
- デバイスの取得
- 通知の設定


## 概要

MaBeeeAppクラスはこのSDKの中心となるクラスです。
このクラスには以下のような機能があります。
- iOSデバイスのBluetoothの管理 ([CoreBluetooth/CBCentralManager](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/)の保持・管理)
- MaBeeeのスキャン・接続
- MaBeeeDeviceオブジェクトの生成・管理
- MaBeeeDeviceおよびBluetoothの状態などの通知


## インスタンスの取得

### instance

MaBeeeAppのシングルトンのインスタンスを取得します。

#### Objective-C

```objc
+ (MaBeeeApp *)instance;
```

#### Swift

```swift
class func instance() -> MaBeeeApp!
```

- 初回呼び出し時には生成も行ないます。
- 生成時にCBCentralManagerのインスタンス化・初期化も行ないます。
- 2回め以降の呼び出しは単にグローバル変数のインスタンスを返すだけです。

---

### finalizeApp

MaBeeeAppのインスタンスのリソースの解放を行ないます。

#### Objective-C

```objc
- (void)finalizeApp;
```

#### Swift

```swift
func finalizeApp()
```

- 通常使いません。
- 今後消す予定です。


## iOSデバイスのBluetoothの状態取得

### centralManagerState

[CBCentralManager/state](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/#//apple_ref/occ/instp/CBCentralManager/state)を返します。

#### Objective-C

```objc
- (CBCentralManagerState)centralManagerState;
```

#### Swift

```swift
func centralManagerState() -> CBCentralManagerState
```

- 値の詳細は[こちら](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/#//apple_ref/swift/enum/c:@E@CBCentralManagerState)を参照してください。
- この値により、iOSデバイスのBluetoothの状態が取得できます。
- この値が変更された場合、例えばユーザがBluetoothをオフにした場合などは、MaBeeeCentralManagerDidUpdateNotificationが通知されます。


## MaBeeeのスキャン

### startScan

### - (void)stopScan;
- (BOOL)isScanning;


typedef void (^MaBeeeScanHandler)(NSArray<MaBeeeDevice *> *devices);

## 通知の設定



## デバイスの取得



## 接続
