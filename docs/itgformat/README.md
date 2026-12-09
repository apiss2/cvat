# 領域と矩形を専用形式で入出力する

[追加機能の一覧](../README.md) / [アノテーション操作](../annotation/README.md)

領域のマスクと矩形を複数のファイルで保存する独自形式 **ITGformat** を、CVATで読み書きする機能です。形式の選択欄では `ITGformat 1.0` と表示されます。対象は2D画像のタスク、ジョブ、プロジェクトです。

「ITGformat」では、画像の寸法とクラスの対応表を `.hdr`、圧縮した領域データを `.re4`、矩形を `.bb` に保存します。以下では、それぞれHDR、RE4、BBと記します。

## 利用できる機能

入力では、HDRの画素幅とビット対応表を読み取り、RE4の領域とBBの矩形をCVATへ変換します。出力では、対象に含まれるクラスから対応表と画素幅を選び直します。固定の16bit形式として扱いません。

画素間隔の出力には、DICOMの情報を画像単位で保存するタグ **DicomTag** の `PixelSpacing` 属性を使います。「DicomTag」の保存方法は[DICOM取り込み](../annotation/dicom-import.md)を参照してください。
DICOMのPixelSpacingの順序に従い、第2値をx、第1値をyとしてHDRに書き込みます。
zは1です。
属性がない場合や値が不正な場合は、従来どおりすべて1にします。

領域の変換では、同一クラスを和集合にし、異なるクラスの重なりとマスクの穴を保持します。点、折れ線、その他のタグ、骨格など非対応の種類のアノテーションは出力時に無視し、画像と対応する形状は保持します。回転矩形、対応する形状の不正なデータ、不正なファイル、曖昧な画像対応はエラーにします。詳細は[形式仕様](format_spec.md)を参照してください。

## ファイルの配置

| 配置 | 役割 |
| --- | --- |
| `cvat/apps/dataset_manager/formats/itgformat/` | HDR、RE4、BBとCVATの変換 |
| `cvat/apps/dataset_manager/formats/registry.py` | 形式の登録 |
| `components/itgformat/` | バックエンド用Compose |
| `components/itgformat/tests/` | 単体試験と実依存確認 |

各モジュールの責務と変換順序は[設計](design.md)に記載しています。Dockerfileはルートの公式ファイルを使用し、専用Dockerfileは複製しません。

## 導入と運用

導入は[共通運用手順](../extensions/README.md)に従います。共通の設定ファイルと管理コマンドを使います。APIだけでなく、すべてのバックエンドworkerへ同じITGformat入りイメージを適用します。

```bash
./components/extensions/cvatctl up
./components/extensions/cvatctl check
```

更新は[更新手順](../extensions/update.md)に従います。形式ごとの説明に停止やバックアップ手順を重複して掲載しません。

## 確認方法

単体試験は`components/itgformat/tests`、実際のCVATとDatumaroを使う確認は`components/itgformat/tests/check_in_cvat.py`です。`cvatctl check`は登録とイメージの一致を全バックエンドで調べ、実依存関係の確認をAPI、import worker、export workerで実行します。

これらは、実データを使ったHTTP経由の入出力や画面操作の代わりにはなりません。実ファイルを別の試験タスクへ取り込み、出力して比較してください。

## 制限と保守対象

ITGformatでは、入力時のビット番号、画素幅、属性、追跡ID、描画順、インスタンスの区別をCVATとの往復で保持しません。許容する形状と情報損失は、[形式仕様](format_spec.md)で確認してください。

CVAT更新時は、形式の登録方法、抽出器、マスク変換、プロジェクト入力の呼出し規約を確認します。既存workerを新しい公式イメージのまま動かす構成は、起動前検査で拒否します。
