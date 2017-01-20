- [概要](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/MaBeeeDevice#%E6%A6%82%E8%A6%81)
- [インスタンスの取得](#%E3%82%A4%E3%83%B3%E3%82%B9%E3%82%BF%E3%83%B3%E3%82%B9%E3%81%AE%E5%8F%96%E5%BE%97)
- [MaBeeeのプロパティ](#mabeee%E3%81%AE%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3)
- [プロパティの更新要求](#%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E6%9B%B4%E6%96%B0%E8%A6%81%E6%B1%82)
- [MaBeeeDeviceState](#mabeeedevicestate)


## 概要

MaBeeeDeviceクラスはMaBeeeを抽象化したクラスです。次のような機能があります。
- MaBeeeのプロパティの取得・更新
- MaBeeeのプロパティの設定（pwmDuty, 出力の設定)

---

## インスタンスの取得

インスタンスはMaBeeeApp内部でスキャン時に生成されます。
[MaBeeeApp](../MaBeeeApp/)のdevicesから取得してください。

---

## MaBeeeのプロパティ

- MaBeeeのデバイスの情報をプロパティとして持ちます。
- Objective-CからもSwiftからも、maBeeeDevice.identifierなどの形で取得できます。
- pwmDutyのみ設定可能です。それ以外は読み込みのみ可能です。

---

### identifier

MaBeeeSDKにおける、デバイスのIDです。

#### Objective-C

```objc
@property (readonly, nonatomic) NSUInteger identifier;
```

#### Swift

```swift
var identifier: UInt { get }
```

- アプリの起動ごとに番号が変わります。
- スキャンで発見したMaBeeeのperipheralIdに連番を振ったものです。
- 同じperipheralIdであれば同じ値になります。

---

### peripheralId

CoreBluetoothの[CBPeripheral/identifier](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBPeripheral_Class/#//apple_ref/occ/instp/CBPeripheral/identifier)を文字列化した値です。

#### Objective-C

```objc
@property (readonly, nonatomic, strong) NSString *peripheralId;
```

#### Swift

```swift
var peripheralId: String! { get }
```

- CBPeripheral.identifier.UUIDStringを返しています。
- 詳細はCoreBluetoothのドキュメント等を参照してください。

---

### name

MaBeeeデバイスの名前です。

#### Objective-C

```objc
@property (readonly, nonatomic, strong) NSString *name;
```

#### Swift

```swift
var name: String! { get }
```

- スキャンでヒットする名前です。
- MaBeeeユーザが変更可能です。ただし現在はSDKからの変更はできません。
- 接続中に変更された場合、実際のデバイスに記憶されているものと異なる場合があります。

---

### rssi

RSSIです。


#### Objective-C

```objc
@property (readonly, nonatomic) int rssi;
```

#### Swift

```swift
var rssi: Int32 { get }
```

- 電波の受信感度です。
- スキャン中は自動更新されます。
- スキャンしていない場合、接続中のデバイスのRSSIは[updateRssi](#updaterssi)関数で更新する必要があります。

---

### rssiUpdatedAt

現在のrssiが設定された時間です。

#### Objective-C

```objc
@property (readonly, nonatomic) NSDate *rssiUpdatedAt;
```

#### Swift

```swift
var rssiUpdatedAt: NSDate! { get }
```

---

### batteryVoltage

MaBeeeにセットされている単４電池の電圧です。

#### Objective-C

```objc
@property (readonly, nonatomic) float batteryVoltage;
```

#### Swift

```swift
var batteryVoltage: Float { get }
```

- 初期値は0です。
- [updateBatteryVoltage](#updatebatteryvoltage)関数で更新する必要があります。

---

### batteryVoltageUpdatedAt

現在のbatteryVoltageの値が設定された時間です。

#### Objective-C

```objc
@property (readonly, nonatomic) NSDate *batteryVoltageUpdatedAt;
```

#### Swift

```swift
var batteryVoltageUpdatedAt: NSDate! { get }
```

---

### state

MaBeeeの接続状態です。

#### Objective-C

```
@property (readonly, nonatomic) MaBeeeDeviceState state;
```

#### Swift

```swift
var state: MaBeeeDeviceState { get }
```

- 値の詳細については[MaBeeeDeviceState](#mabeeedevicestate)を参照してください。
- 基本的には[CBPeripheral/state](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBPeripheral_Class/#//apple_ref/occ/instp/CBPeripheral/state)と同じ内容ですが、接続後のMaBeee固有の処理の時間がConnectingに含まれます。

---

### pwmDuty

MaBeeeの出力の値です。

#### Objective-C

```objc
@property (nonatomic) int pwmDuty;
```

#### Swift

```swift
var pwmDuty: Int32
```

- 初期値0です。
- disconnectModeで切断後の挙動を設定できます。
- 設定した値がMaBeeeに設定されます。
- MaBeeeからの取得は行ないません。設定した値が取得できます。


---

### diconnectMode

Bluetooth接続が切断したときにMaBeeeのPWM Dutyの値をどうするかを設定します。

#### Objective-C

```objc
@property (nonatomic) MaBeeeDeviceDisconnectMode disconnectMode;
```

#### Swift

```swift
var disconnectMode: MaBeeeDeviceDisconnectMod { get }
```

値の詳細については[MaBeeeDeviceDisconnectMode](#mabeeedevicedisconnectmode)を参照してください。

---

## プロパティの更新要求

- 接続中に状態が変わるプロパティについては、更新要求を投げる仕様となっています。
- 更新結果はプロパティの値に反映されます。
- 更新されたかどうかは、タイムスタンプで判断するか、Notificationで受け取ることができます。

---

### updateRssi

rssiの値を非同期に更新します。

#### Objective-C

```objc
- (void)updateRssi;
```

#### Swift

```swift
func updateRssi()
```

- rssiの値が非同期に更新されます。
- rssiUpdatedAtのタイムスタンプも同時に更新されます。
- MaBeeeDeviceRssiDidUpdateNotificationで更新通知を受け取ることができます。

---

### updateBatteryVoltage

batteryVoltageの値を非同期に更新します。

#### Objective-C

```objc
- (void)updateBatteryVoltage;
```

#### Swift

```swift
func updateBatteryVoltage()
```

- batteryVoltageの値が非同期に更新されます。
- batteryVoltageUpdatedAtのタイムスタンプも同時に更新されます。
- MaBeeeDeviceBatteryVoltageDidUpdateNotificationで更新通知を受け取ることができます。

---

## MaBeeeDeviceState

MaBeeeの接続状態を表すEnumです。

#### Objective-C
```objc
typedef enum {
  MaBeeeDeviceStateDisconnected,
  MaBeeeDeviceStateConnecting,
  MaBeeeDeviceStateConnected
} MaBeeeDeviceState;
```

#### Swift
```swift
enum MaBeeeDeviceState : Int {
    case Disconnected
    case Connecting
    case Connected
}
```

#### MaBeeeDeviceStateDisconnected, Disconnected
- 接続していない状態です。

#### MaBeeeDeviceStateConnecting, Connecting
- 接続しようとしている状態です。
- 接続が一時的に切断して、再接続をしようとしている状態です。

#### MaBeeeDeviceStateConnected, Connected
- 接続している状態です。


## MaBeeeDeviceDisconnectMode

Bluetooth接続が切断した後のMaBeeeの挙動を表すEnumです。

#### Objctive-C
``` objc
typedef enum {
  MaBeeeDeviceDisconnectModeReset,
  MaBeeeDeviceDisconnectModeContinue
} MaBeeeDeviceDisconnectMode;
```

#### Swift
``` swift
enum MaBeeeDeviceDisconnectMode : Int {
    case Reset
    case Continue
}
```

#### MaBeeeDeviceDisconnectModeReset, Reset
- Bluetooth接続が切断すると、MaBeee本体のPWM Dutyが0になります。

#### MaBeeeDeviceDisconnectModeContinue, Continue
- Bluetooth接続が切断しても、MaBeee本体のPWM Dutyは接続中の値のままとなります。

