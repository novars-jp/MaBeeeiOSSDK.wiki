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

## スキャンの開始と停止

- スキャンの開始はMaBeeeAppクラスのstartScan関数で行ないます。コールバックを指定するとスキャンにヒットしたデバイスを引数に呼ばれます。
- スキャンの停止はMaBeeeAppクラスのstopScan関数で行ないます。
- ここではviewDidAppearでスキャン開始、viewWillDisappearでスキャンを停止します。
- 単純にヒットしたMaBeeeDeviceをコンソールに出力しています。

**Objective-C**

```objc
- (void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear:animated];
  [MaBeeeApp.instance addObserver:self selector:@selector(receiveNotification:)];
  [MaBeeeApp.instance startScan:^(NSArray<MaBeeeDevice *> *devices) {
    self.devices = devices;
    [self.tableView reloadData];
  }];
}

- (void)viewWillDisappear:(BOOL)animated {
  [super viewWillDisappear:animated];
  [MaBeeeApp.instance removeObserver:self];
  [MaBeeeApp.instance stopScan];
}

```swift
  override func viewDidAppear(animated: Bool) {
    super.viewDidAppear(animated)
    MaBeeeApp.instance().addObserver(self, selector: #selector(receiveNotification(_:)))
    MaBeeeApp.instance().startScan({(devices: [MaBeeeDevice]!) in
      self.maBeeeDevices = devices
      self.tableView.reloadData()
    })
  }

  override func viewWillDisappear(animated: Bool) {
    super.viewDidAppear(animated)
    MaBeeeApp.instance().removeObserver(self)
    MaBeeeApp.instance().stopScan()
  }
```

[<MaBeeeDevice: 0x155b8240>, <MaBeeeDevice: 0x156b4b20>]

2016-08-22 16:58:28.653 ScanUI[2674:549912] (
    "<MaBeeeDevice: 0x16d483d0>",
    "<MaBeeeDevice: 0x16e5ba80>",
    "<MaBeeeDevice: 0x16d50ab0>"
)