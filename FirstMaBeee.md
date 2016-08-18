
## 概要

- とりあえず簡単にMaBeeeを使ってみることを目的としたサンプルプロジェクトです。
- samples配下のFirstMaBeee(Objective-C), FirstMaBeeeSwift(Swift)がそれになります。言語は違いますが内容は全く同じです。


## ライブラリのインポート

- Embedded BinariesにMaBeee.frameworkをドラッグドロップして追加します。

![Embedded Binaries](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/embedded_binaries.png)

- [くわしくはこちら](%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)


## UIの作成

1. Storyboardで、Scanボタン1つと、スライダーをもつ画面を作ります。

![Embedded Binaries](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/images/first_mabeee_storyboard.png)

2. ScanボタンのTouch up insideと、SliderのValue changedを

## MaBeeeScanViewController