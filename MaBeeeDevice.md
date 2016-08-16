## 概要

MaBeeeDeviceクラスはMaBeeeそのものを扱うためのクラスで、以下の機能を提供します。
- MaBeeeの情報の取得
- MaBeeeの情報の更新要求
- MaBeeeの出力の設定


## インスタンスの取得

インスタンスはMaBeeeApp内部でスキャン時に生成されます。
[MaBeeeApp](../MaBeeeApp/)のdevicesから取得してください。


## MaBeeeの情報の取得

MaBeeeのデバイスの情報をプロパティとして持ちます。


### identifier

デバイスのIDです。


### peripheralId

CoreBluetoothの[CBPeripheral/identifier](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/CBPeripheral_Class/#//apple_ref/occ/instp/CBPeripheral/identifier)の値です。

```objc
@property (readonly, nonatomic, strong) NSString *peripheralId;
```


### name

MaBeeeデバイスの名前です。

```objc
@property (readonly, nonatomic, strong) NSString *name;
```


### rssi

RSSIです。

```objc
@property (readonly, nonatomic) int rssi;
```


### rssiUpdatedAt

```objc
@property (readonly, nonatomic) NSDate *rssiUpdatedAt;
```


### batteryVoltage

```objc
@property (readonly, nonatomic) float batteryVoltage;
```


### batteryVoltageUpdatedAt

```objc
@property (readonly, nonatomic) NSDate *batteryVoltageUpdatedAt;
```


### state

MaBeeeの接続状態です。

```
@property (readonly, nonatomic) MaBeeeDeviceState state;
```

詳細については[MaBeeeDeviceState](#mabeeedevicestate)を参照してください。


## プロパティの更新要求

### updateRssi

### updateBatteryVoltage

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

