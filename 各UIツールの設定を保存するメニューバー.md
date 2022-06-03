## 目的
- Mayaを立ち上げた際に前の設定が反映されるようにするため

## 手段

reset settings 何もjson設定がされていないUIに戻す

restore settings 一度json設定がされているUIに戻す

save settings 現状態のUIをjson設定に保存する

import settings 別の場所からjson設定をインポートする

export settings 別の場所でもjson設定を使えるようにエクスポートする

__init__(self):
 if dataフォルダに同じスクリプトの名前があったら:
  dataフォルダを読み込む
 else:
  _settingsフォルダを読み込む
