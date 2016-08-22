## 概要

- MaBeeeDeviceのスキャン・接続をするサンプルプロジェクトです。
- samples配下のScanUI(Objective-C), ScanUISwift(Swift)がそれになります。言語は違いますが内容は全く同じです。


## ライブラリのインポート

- Embedded BinariesにMaBeee.frameworkをドラッグドロップして追加します。

![Embedded Binaries](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/embedded_binaries.png)

- ViewControllerにインポート宣言を追加します。

- **Objective-C**

```objc
@import MaBeeeSDK;
```

- **Swift**

```swift
import MaBeeeSDK
```

- [くわしくはこちら](%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)


## UIの作成

### 1. Storyboard

1. ScanボタンとSliderがある画面を作成します。
1. Navigation Controllerを追加します。サンプルではRoot View ControllerのタイトルをScan View Controllerに変更してあります。
1. ScanTableViewControllerクラスを作成して、Storyboard上のViewControllerに対応させます。

![ScanUI](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/scan_ui_storyboard.png)

![ScanTableViewController](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/scan_table_view_controller.png)

### 2. Scanボタン

- 実行してScanボタンを押すと、Navigation ControllerがModalで表示されるようにします。
- ScanボタンのTriggered Seguesのacionと、追加したNavigation Controllerを接続して、Present Modallyを選択します。

### 3. Slider

- こちらは[FirstMaBeee](FirstMaBeee)と同じようにViewControllerクラスに接続して、ソースを記述します。

**Objective-C**

```objc
- (IBAction)sliderValueChanged:(UISlider *)slider {
  for (MaBeeeDevice *device in MaBeeeApp.instance.devices) {
    device.pwmDuty = (int)(slider.value * 100);
  }
}
```

**Swift**

```swift
@IBAction func sliderValueChanged(slider: UISlider) {
  for device in MaBeeeApp.instance().devices() {
    device.pwmDuty = Int32(slider.value * 100)
  }
}
```

## ScanTableViewController

- 作成してStoryboardに紐付けた新しいクラスです。このクラスでスキャン・接続などの説明をします。

### 1. Doneボタンの設置

- 本題に入る前に、Doneボタンを作成してScanTableViewControllerを閉じれるようにします。

**Objective-C**

```objc
- (void)viewDidLoad {
  [super viewDidLoad];
  self.navigationItem.leftBarButtonItem = [[UIBarButtonItem alloc]
                                           initWithBarButtonSystemItem:UIBarButtonSystemItemDone
                                           target:self
                                           action:@selector(doneButtonPressed:)];
}

- (void)doneButtonPressed:(UIBarButtonItem *)doneButton {
  [self dismissViewControllerAnimated:YES completion:NULL];
}
```

**Swift**

```swift
  override func viewDidLoad() {
    super.viewDidLoad()
    self.navigationItem.leftBarButtonItem = UIBarButtonItem(barButtonSystemItem: .Done,
                                                            target: self,
                                                            action: #selector(doneButtonPressed))
  }

  func doneButtonPressed() {
    self.dismissViewControllerAnimated(true, completion: nil)
  }
```





Scanボタン、UpdateボタンのTouch up insideとViewControllerを接続します。

**Objective-C**
```objc
- (IBAction)scanButtonPressed:(UIButton *)sender {
}

- (IBAction)updateButtonPressed:(UIButton *)sender {
}
```

#### Swift

```swift
@IBAction func scanButtonPressed(sender: UIButton) {
}

@IBAction func updateButtonPressed(sender: UIButton) {
}
```

### 3. TextView

TextViewのReferencing OutletsとViewControllerを接続します。

**Objective-C**

```objc
@interface ViewController ()
@property (weak, nonatomic) IBOutlet UITextView *textView;
@end
```

**Swift**

```swift
@IBOutlet weak var textView: UITextView!
```

## MaBeeeScanViewController

- MaBeeeScanViewControllerはMaBeeeDeviceのスキャンと接続を簡単に実装できるUIを提供します。
- Scanボタンが押されたときに、MaBeeeScanViewControllerを生成して表示するコードを追加します。
- 単純にインスタンスを生成して、show関数を呼ぶだけです。

**Objective-C**

```objc
- (IBAction)scanButtonPressed:(UIButton *)sender {
  MaBeeeScanViewController *vc = MaBeeeScanViewController.new;
  [vc show:self];
}
```

**Swift**

```swift
@IBAction func scanButtonPressed(sender: UIButton) {
  let vc = MaBeeeScanViewController()
  vc.show(self)
}
```

### スキャン実行

- ビルドして実行します。
- iOSのBluetoothがONになっているかを確認してください。
- MaBeeeをおもちゃなどにセットして、おもちゃなどの電源をONにしてください。
- スキャンボタンを押すと、MaBeeeScanViewControllerが表示されます。
- 2台のMaBeeeがある状態です。
- セルには、MaBeeeの名前、RSSI、接続しているかどうかのアイコンが表示されます。

![MaBeeeScanViewController](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/scan.png)


### 接続

- セルをタップすると接続します。
- 接続すると赤いアイコンになります。

![MaBeeeScanViewController](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/scan_connected.png)


## MaBeeeAppからの通知の受信設定

- MaBeeeAppはシングルトンのインスタンスで、BluetoothやMaBeeeDeviceなどを管理します。
- MaBeeeAppから、Bluetoothの状態の変化、デバイスの切断、プロパティの更新などの通知を受信することができます。
- ここでは、ViewControllerのviewDidAppearで通知の受けるように設定、viewWillDisappearで通知を受けないように設定しています。
- 通知を受信するreceiveNotification関数についてはここでは定義のみとします。
- [通知についてくわしくはこちら](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/MaBeeeApp#%E9%80%9A%E7%9F%A5%E3%81%AE%E8%A8%AD%E5%AE%9A)

**Objective-C**

```objc
- (void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear:animated];
  [MaBeeeApp.instance addObserver:self selector:@selector(receiveNotification:)];
}

- (void)viewWillDisappear:(BOOL)animated {
  [super viewWillDisappear:animated];
  [MaBeeeApp.instance removeObserver:self];
}

- (void)receiveNotification:(NSNotification *)notification {
}
```

**Swift**

```swift
override func viewDidAppear(animated: Bool) {
  super.viewDidAppear(animated)
  MaBeeeApp.instance().addObserver(self, selector: #selector(ViewController.receiveNotification(_:)))
}

override func viewWillDisappear(animated: Bool) {
  super.viewWillDisappear(animated)
  MaBeeeApp.instance().removeObserver(self)
}

func receiveNotification(notification: NSNotification) {
｝
```


## MaBeeeDeviceの取得・プロパティの更新

- MaBeeeDeviceは、MaBeeeAppクラスのシングルトンインスタンスが保持・管理しています。
- MaBeeeAppクラスのdevices関数で、MaBeeeDeviceの配列が取得できます。
- updateRssi, updateBatteryVoltage関数でそれぞれのプロパティの更新を指示します。
- ここではUpdateボタンが押されたときに、MaBeeeDeviceを取得して、updateRssi, updateBatteryVoltage関数を呼んでいます。

**Objective-C**

```objc
- (IBAction)updateButtonPressed:(UIButton *)sender {
  for (MaBeeeDevice *device in MaBeeeApp.instance.devices) {
    [device updateRssi];
    [device updateBatteryVoltage];
  }
}
```

**Swift**

```swift
@IBAction func updateButtonPressed(sender: UIButton) {
  for device in MaBeeeApp.instance().devices() {
    device.updateRssi()
    device.updateBatteryVoltage()
  }
}
```

## 通知の受信、プロパティの取得、画面表示

### appendLine

- TextViewに行を追加する簡単なappendLine関数を用意します。

**Objective-C**

```objc
- (void)appendLine:(NSString *)line {
  self.textView.text = [self.textView.text stringByAppendingFormat:@"%@\n", line];
}
```

**Swift**

```swift
func appendLine(line: String) {
  textView.text = textView.text + line + "\n"
}
```

### receiveNotification

- MaBeeeAppからの通知を受けるように設定した、receiveNotification関数で値の取得・表示を行ないます。
- ややソース見づらいかもしれませんが、以下の処理を行ないます。
  1. notification.nameが以下の2つのいずれかのみ処理する
    - MaBeeeDeviceRssiDidUpdateNotificationRSSI
    - MaBeeeDeviceBatteryVoltageDidUpdateNotification
  1. notification.userInfoにMaBeeeDeviceIdentifierというキーでデバイスのidentifierが入ってくるので取得
  1. MaBeeeAppからデバイスのidentifierに紐づくMaBeeeDeviceのインスタンスを取得
  1. MaBeeeDeviceのインスタンスから更新されたRSSIもしくはBatteryVoltageを取得して行追加

**Objective-C**

```objc
- (void)receiveNotification:(NSNotification *)notification {

  if ([MaBeeeDeviceRssiDidUpdateNotification isEqualToString:notification.name]) {
    NSUInteger identifier = [notification.userInfo[@"MaBeeeDeviceIdentifier"] unsignedIntegerValue];
    MaBeeeDevice *device = [MaBeeeApp.instance deviceWithIdentifier:identifier];
    NSString *line = [NSString stringWithFormat:@"%@ RSSI: %d", device.name, device.rssi];
    [self appendLine:line];
    return;
  }

  if ([MaBeeeDeviceBatteryVoltageDidUpdateNotification isEqualToString:notification.name]) {
    NSUInteger identifier = [notification.userInfo[@"MaBeeeDeviceIdentifier"] unsignedIntegerValue];
    MaBeeeDevice *device = [MaBeeeApp.instance deviceWithIdentifier:identifier];
    NSString *line = [NSString stringWithFormat:@"%@ Volgate: %f", device.name, device.batteryVoltage];
    [self appendLine:line];
    return;
  }
}
```

**Swift**

```swift
func receiveNotification(notification: NSNotification) {
  switch notification.name {
  case MaBeeeDeviceRssiDidUpdateNotification:
    if let identifier = notification.userInfo?["MaBeeeDeviceIdentifier"] as? UInt,
      device = MaBeeeApp.instance().deviceWithIdentifier(identifier) {
        appendLine(device.name + " RSSI : " + String(device.rssi))
      }
  case MaBeeeDeviceBatteryVoltageDidUpdateNotification:
    if let identifier = notification.userInfo?["MaBeeeDeviceIdentifier"] as? UInt,
      device = MaBeeeApp.instance().deviceWithIdentifier(identifier) {
      appendLine(device.name + " Volgate : " + String(device.batteryVoltage))
    }
  default:
    print(notification.name)
    print(notification.userInfo)
  }
}
```

### 実行

- ビルドして実行します。
- iOSのBluetoothがONになっているかを確認してください。
- MaBeeeをおもちゃなどにセットして、おもちゃなどの電源をONにしてください。
- スキャンボタンを押すと、MaBeeeScanViewControllerが表示されます。
- セルをタップしてMaBeeeに接続します。
- 閉じるボタンでMaBeeeScanViewControllerを閉じます。
- Updateボタンを押すと、以下のように画面が更新されるはずです。

![update_properties_result](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/update_properties_result.png)








