## 概要

- MaBeeeDeviceをスキャンして接続する部分のUIを提供します。
- このUIを使用せず、MaBeeeAppの機能でも同等のUIを提供することは可能です。
- とりあえず簡単に使ってみるのを目的としています。

## 表示

### show

MaBeeeScanViewControllerを表示します。

#### Objective-C

```objc
- (void)show:(UIViewController *)parentViewController;
```

#### Swift

```swift
public func show(parentViewController: UIViewController!)
```

- 表示後、スキャンを開始します。
- 閉じるボタンを押すと、スキャンを停止します。
- セルにスキャンされたMaBeeeDeviceオブジェクトを表示します。
- セルのタップでMaBeeeDeviceの接続・切断を行ないます。


