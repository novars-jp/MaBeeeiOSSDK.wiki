- [概要](#%E6%A6%82%E8%A6%81)
- [インスタンスの取得](#%E3%82%A4%E3%83%B3%E3%82%B9%E3%82%BF%E3%83%B3%E3%82%B9%E3%81%AE%E5%8F%96%E5%BE%97)
- [iOSデバイスのBluetoothの状態取得](#ios%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AEbluetooth%E3%81%AE%E7%8A%B6%E6%85%8B%E5%8F%96%E5%BE%97)
- [MaBeeeDeviceのスキャン](#mabeeedevice%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3)
- [MaBeeeDeviceの取得](#mabeeedevice%E3%81%AE%E5%8F%96%E5%BE%97)
- [MaBeeeDeviceとの接続](#mabeeedevice%E3%81%A8%E3%81%AE%E6%8E%A5%E7%B6%9A)
- [通知の設定](#%E9%80%9A%E7%9F%A5%E3%81%AE%E8%A8%AD%E5%AE%9A)


## 概要

jp.novars.mabeee.AppクラスはこのSDKの中心となるクラスです。
このクラスには以下のような機能があります。
- AndroidデバイスのBluetoothの管理 ([CoreBluetooth/CBCentralManager](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/)の保持・管理)
- MaBeeeのスキャン・接続
- MaBeeeDeviceオブジェクトの生成・管理
- MaBeeeDeviceおよびBluetoothの状態などの通知

---

## インスタンスの取得

### instance

MaBeeeAppのシングルトンのインスタンスを取得します。

#### Objective-C

```objc
+ (MaBeeeApp *)instance;
```

#### Swift

```swift
public class func instance() -> MaBeeeApp!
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
public func finalizeApp()
```

- 通常使いません。
- 今後消す予定です。

---

## iOSデバイスのBluetoothの状態取得

### centralManagerState

[CBCentralManager/state](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/#//apple_ref/occ/instp/CBCentralManager/state)を返します。

#### Objective-C

```objc
- (CBCentralManagerState)centralManagerState;
```

#### Swift

```swift
public func centralManagerState() -> CBCentralManagerState
```

- 値の詳細は[こちら](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/#//apple_ref/swift/enum/c:@E@CBCentralManagerState)を参照してください。
- この値により、iOSデバイスのBluetoothの状態が取得できます。
- この値が変更された場合、例えばユーザがBluetoothをオフにした場合などは、MaBeeeCentralManagerDidUpdateNotificationが通知されます。

---

## MaBeeeDeviceのスキャン

### startScan

スキャンを開始します。

#### Objective-C

```objc
- (void)startScan:(MaBeeeScanHandler)scanHandler;
```

#### Swift

```swift
public func startScan(scanHandler: MaBeeeScanHandler!)
```

- scanHandler
  - [MaBeeeScanHandler](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/MaBeeeApp/_edit#mabeeescanhandler)
  - スキャン時に更新データを受け取るハンドラです。
  - MaBeeeDeviceが追加・削除された場合に呼び出されます。
  - 引数のdevicesをテーブルビューに表示するなどが可能です。

---

### MaBeeeScanHandler

スキャン時に更新データを受け取るハンドラです。

#### Objective-C

```objc
typedef void (^MaBeeeScanHandler)(NSArray<MaBeeeDevice *> *devices);
```

#### Swift

```swift
public typealias MaBeeeScanHandler = ([MaBeeeDevice]!) -> Void
```

- [startScan](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/MaBeeeApp/_edit#startscan)の引数のハンドラの型です。

---

### stopScan

スキャンを停止します。

#### Objective-C

```objc
- (void)stopScan;
```

#### Swift

```swift
public func stopScan()
```

---

### isScanning

現在のスキャンしているかを返します。

#### Objective-C

```objc
- (BOOL)isScanning;
```

#### Swift

```swift
public func isScanning() -> Bool
```

- スキャン中の場合はYES/ture, スキャンしていない場合はNO/falseを返します。

---

## MaBeeeDeviceの取得

### devices

MaBeeeAppが管理するMaBeeeDeviceの配列を返します。

#### Objective-C

```objc
- (NSArray<MaBeeeDevice *> *)devices;
```

#### Swift

```swift
public func devices() -> [MaBeeeDevice]!
```

- スキャン時はスキャンで発見したMaBeeeDeviceオブジェクトも含まれます。
- スキャンしていない時は、接続あるいは接続しようとしているMaBeeeDeviceオブジェクトのみとなります。

---

### deviceWithIdentifier

デバイスのIDに対するデバイスを返します。

#### Objective-C

```objc
- (MaBeeeDevice *)deviceWithIdentifier:(NSUInteger)identifier;
```

#### Swift

```
public func deviceWithIdentifier(identifier: UInt) -> MaBeeeDevice!
```

- 存在しない場合はnilを返します。

---

## MaBeeeDeviceとの接続

### connect

MaBeeeDeviceに接続します。

#### Objective-C

```objc
- (void)connect:(MaBeeeDevice *)device;
```

#### Swift

```swift
public func connect(device: MaBeeeDevice!)
```

- 引数
  - device
    - 接続するMaBeeeDeviceオブジェクト

---

### disconnect

MaBeeeDeviceを切断します。

#### Objective-C

```objc
- (void)disconnect:(MaBeeeDevice *)device;
```

#### Swift

```swift
public func disconnect(device: MaBeeeDevice!)
```

- 引数
  - device
    - 切断するMaBeeeDevice
- この関数で切断したMaBeeeDeviceを再取得するには、スキャンする必要があります。

---

## 通知の設定

### addObserver

MaBeeeAppからの通知を受け取るオブジェクトとセレクタを追加します。

#### Objective-C

```objc
- (void)addObserver:(id)observer selector:(SEL)selector;
```

#### Swift
```swift
public func addObserver(observer: AnyObject!, selector: Selector)
```

- 引数
  - observer
    - 通知を受け取るオブジェクトを指定します。
  - selector
    - 通知を受け取る関数を指定します。
- 通常はUIViewControllerのviewDidAppearなどで設定します。

---

### removeObserver

MaBeeeAppの通知を受け取るオブジェクトを削除します。

#### Objective-C

```objc
- (void)removeObserver:(id)observer;
```

#### Swift

```swift
public func removeObserver(observer: AnyObject!)
```

- 引数
  - observer
    - 削除対象のオブジェクト
- 通常はUIViewControllerのviewWillDisappearなどで削除します。

---

### MaBeeeCentralManagerDidUpdateNotification

[CBCentralManager/state](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBCentralManager_Class/#//apple_ref/occ/instp/CBCentralManager/state)が変更されたときの通知です。

#### Objective-C

```objc
extern NSString *MaBeeeCentralManagerDidUpdateNotification;
```

#### Swift
```swift
public let MaBeeeCentralManagerDidUpdateNotification: String
```

- userInfoに"CBCentralMangaerState"というキーで、変更後の値が格納されています。

---

### MaBeeeDeviceDidConnectNotification

MaBeeeへの接続が完了したときの通知です。

#### Objective-C

```objc
extern NSString *MaBeeeDeviceDidConnectNotification;
```

#### Swift

```swift
public let MaBeeeDeviceDidConnectNotification: String
```

- userInfoに"MaBeeeDeviceIdentifier"というキーで、接続が完了したMaBeeeDeviceのidentifierが格納されています。

---

### MaBeeeDeviceDidDisconnectNotification

MaBeeeとの接続が解除されたときの通知です。

#### Objective-C

```objc
extern NSString *MaBeeeDeviceDidDisconnectNotification;
```

#### Swift

```swift
public let MaBeeeDeviceDidDisconnectNotification: String
```

- userInfoに"MaBeeeDeviceIdentifier"というキーで、接続が解除されたしたMaBeeeDeviceのidentifierが格納されています。

---

### MaBeeeDeviceRssiDidUpdateNotification

RSSIが更新されたときの通知です。

#### Objective-C

```objc
extern NSString *MaBeeeDeviceRssiDidUpdateNotification;
```

#### Swift

```swift
public let MaBeeeDeviceRssiDidUpdateNotification: String
```

- userInfoに"MaBeeeDeviceIdentifier"というキーで、RSSIが更新されたMaBeeeDeviceのidentifierが格納されています。

---

### MaBeeeDeviceBatteryVoltageDidUpdateNotification

BatteryVoltageが更新されたときの通知です。

#### Objective-C

```objc
extern NSString *MaBeeeDeviceBatteryVoltageDidUpdateNotification;
```

#### Swift
```swift
public let MaBeeeDeviceBatteryVoltageDidUpdateNotification: String
```

- userInfoの"MaBeeeDeviceIdentifier"というキーで、BatteryVoltageが更新されたMaBeeeDeviceのidentifierが格納されています。
