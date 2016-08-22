- [MaBeeeiOSSDK概要](#mabeeeiossdk%E6%A6%82%E8%A6%81)
- [チュートリアル・サンプルプロジェクト](#%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88)
- [MaBeeeSDKの設定]()
- [クラスの説明]()

---

## MaBeeeiOSSDK概要

- MaBeeeiOSSDKはMaBeeeをiOSから使うためのライブラリです。
- MaBeee.frameworkがそのライブラリ本体です。
- Objective-C, Swiftどちらからでも使用できます。ライブラリ本体はObjective-Cで書かれています。


## チュートリアル・サンプルプロジェクト

- リポジトリに含まれる、サンプルプロジェクトについての説明です。
- すぐに動かすか、説明を読むとイメージがつかめると思います。

### [FirstMaBeee](FirstMaBeee)

- とりあえず最も簡単にMaBeeeを使ってみるのが目的のプロジェクトです。
- ソースコード１０行くらいで、MaBeeeの出力をスライダーで変更できます。
- FirstMaBeee(Objctive-C), FirstMaBeeeSwift(Swift)です。


### [UpdateProperties](UpdateProperties)

- RSSI, Battery voltageの値を取得、更新するサンプルです。
- MaBeeeAppからのプロパティ以外の更新通知についても説明します。
- UpdateProperties(Objctive-C), UpdatePropertiesSwift(Swift)です。


### [ScanUI](https://github.com/novars-jp/MaBeeeiOSSDK/wiki/ScanUI)

- スキャン・接続・切断などをするサンプルです。
- UIの細かい部分以外は、MaBeeeScanViewControllerと同じものを実装しています。
- ScanUI(Objective-C), ScanUISwift(Swift)です。


## MaBeeeSDKの設定

- [ライブラリのインポート](%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)


## クラスの説明

- [MaBeeeApp](MaBeeeApp)
- [MaBeeeDevice](MaBeeeDevice)
- [MaBeeeScanViewController](MaBeeeScanViewController)




