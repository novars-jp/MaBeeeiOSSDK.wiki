## 概要

- MaBeeeのプロパティを更新するサンプルプロジェクトです。
- samples配下のUpdateProperties(Objective-C), UpdatePropertiesSwift(Swift)がそれになります。言語は違いますが内容は全く同じです。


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

ScanボタンとUpdateボタン、TextViewがあるUIを作成します。

![Embedded Binaries](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/update_properties_storyboard.png)

### 2. Scanボタン、Updateボタン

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
```


## MaBeeeDeviceの取得・プロパティの更新

- MaBeeeDeviceは、MaBeeeAppクラスのシングルトンインスタンスが保持・管理しています。
- MaBeeeAppクラスのdevices関数で、MaBeeeDeviceの配列が取得できます。
- MaBeeeDeviceのupdateRssi, updateBatteryVoltage関数で





- ここでは、Sliderが変更された時に、MaBeeeAppのインスタンスからMaBeeeDeviceの配列を取得して、pwmDutyにSliderの値を設定します。
- pwmDutyの値は0-100の整数、0~100%の意味です。
- 以下のようにsliderValueChanged関数を修正します。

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

### 実行

- ビルドして実行します。
- iOSのBluetoothがONになっているかを確認してください。
- MaBeeeをおもちゃなどにセットして、おもちゃなどの電源をONにしてください。
- スキャンボタンを押すと、MaBeeeScanViewControllerが表示されます。
- セルをタップしてMaBeeeに接続します。
- 閉じるボタンでMaBeeeScanViewControllerを閉じます。
- Sliderを操作すると、おもちゃなどが動くはずです。






