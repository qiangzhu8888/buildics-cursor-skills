# BUILDICS® API 詳細リファレンス

Version 1.0.1 | 最終更新: 2025.11.17

## 共通ヘッダー

```
Content-Type: application/json;charset=UTF-8
Apikey: {API_KEY}
X-Apikey-Encoding: base64  ← 非ASCII Keyの場合のみ追加
```

## エラーコード

| コード | 説明 |
|--------|------|
| 200 | 成功 |
| 500 | サーバ内部エラー |
| 20001 | 照会エラー（msg/Msgを参照） |

---

## 3.1 資産データ照会 (`/common/queryAssetInfo`)

**レスポンスキー: 大文字 (Code, Msg, Data)**

### リクエスト
```json
{ "udfBuildingId": "building_001", "symbol": "ASSET-12345" }
```

### Data[] フィールド
| フィールド | 型 | 説明 |
|-----------|-----|------|
| symbol | String | 資産記号 |
| assetName | String | 資産名 |
| imageInfo[] | Array | 画像情報（MAX3件） |
| imageInfo[].imageKey | String | 画像ファイルkey |
| imageInfo[].imageDescription | String | 画像説明 |
| pdfList[] | Array | PDFリスト（ユーザーマニュアル+設備図面） |
| pdfList[].title | String | PDFタイトル |
| pdfList[].fileKey | String | PDFファイルkey |
| udfAssetId | String | カスタム資産ID |
| spaceName | String | 部屋名 |
| remark | String | 備考 |
| classBig | String | 大分類 |
| classMedium | String | 中分類 |
| classSmall | String | 小分類 |
| manufacturer | String | 製造業者 |
| model | String | モデル |
| manufacturingDate | String | 製造日 |
| specifications1〜6 | String | 仕様1〜6 |
| userManualURL | String | ユーザーマニュアルURL |
| deviceDrawingURL | String | デバイス図面URL |
| deviceInfo[] | Array | デバイス情報 |
| deviceInfo[].deviceId | String | デバイスID |
| deviceInfo[].deviceSn | String | デバイスSN |
| deviceInfo[].latestRawData | String | 最新RAWデータ（JSON文字列） |
| deviceInfo[].latestDataTime | Long | 最新データ時間（ms） |
| deviceInfo[].typeUnit | String | 単位情報 |
| deviceInfo[].dataValue | String | パース済みデータ値 |

---

## 3.2 空間データ照会 (`/common/querySpaceInfo`)

**レスポンスキー: 大文字 (Code, Msg, Data)**

### リクエスト
```json
{ "udfBuildingId": "building_001", "udfSpaceId": "SPACE-301" }
```

### Data[] フィールド（SpaceInfo）
| フィールド | 型 | 説明 |
|-----------|-----|------|
| udfSpaceId | String | 空間記号 |
| spaceName | String | 空間名 |
| tenantID | String | テナントID |
| tenantName | String | テナント名称 |
| imageInfo[] | Array | 画像情報（MAX3件） |
| pdfList[] | Array | PDF（建築/電気/給排気/衛生/消防/その他 6種） |
| assetInfo[] | Array | 空間内資産情報（3.1と同構造） |

---

## 3.3 カテゴリー別資産検索 (`/common/queryAssetInfoByClass`)

**レスポンスキー: 小文字 (code, msg, data)**

### リクエスト
```json
{
  "udfBuildingId": "building_001",
  "classBig": "空調設備",    // 任意
  "classMedium": "エアコン", // 任意
  "classSmall": ""           // 任意
}
```

### data[] フィールド
3.1の資産フィールド + `floorName`（階名）

---

## 3.4 異常デバイス照会 (`/common/queryAlarmDevice`)

**レスポンスキー: 小文字**

### リクエスト
```json
{ "udfBuildingId": "building_001" }
```

### data[] フィールド
| フィールド | 型 | 説明 |
|-----------|-----|------|
| floorName | String | 階名 |
| spaceName | String | 部屋名 |
| deviceId | String | デバイスID |
| deviceName | String | デバイス名 |
| latestRawData | String | 最新RAWデータ |
| latestDataTime | Long | 最新データ時間（ms） |
| typeUnit | String | 単位情報 |
| dataValue | String | データ値 |
| assetSymbol | String | 資産記号 |
| alertStatus | String | 警報/警報解除 |
| alertTitle | String | アラームタイトル |
| alertLevel | String | アラームレベル |
| alertTypeName | String | アラームカテゴリ名 |
| classBig/Medium/Small | String | 分類 |
| deviceTypeName | String | デバイスタイプ名 |

---

## 3.5 資産分類照会 (`/common/queryClass`)

**レスポンスキー: 小文字**

### リクエスト
```json
{ "udfBuildingId": "building_001" }
```

### レスポンス構造
```json
{
  "code": 200, "msg": "成功", "buildingName": "テクサービル",
  "data": {
    "classBig": [{
      "classBigName": "空調設備", "classBigId": 1,
      "classMedium": [{
        "classMediumName": "エアコン", "classMediumId": 101,
        "classSmall": [{ "classSmallName": "パッケージエアコン", "classSmallId": 10101 }]
      }]
    }]
  }
}
```

---

## 3.6 不具合一覧 (`/common/problem-reports/summaries`)

**レスポンスキー: 小文字**

### リクエスト
```json
{
  "udfBuildingId": "building_001",
  "assetSymbol": "ASSET-12345",
  "startDate": "2023-09-01",  // 任意 (yyyy-mm-dd)
  "endDate": "2024-09-01"     // 任意
}
```

### data[] フィールド
| フィールド | 型 | 説明 |
|-----------|-----|------|
| buildingName | String | ビル名 |
| assetName | String | 資産名 |
| deviceName | String | デバイス名 |
| deviceID | String | デバイスID |
| dataList[].problemReportId | int | 不具合報告ID |
| dataList[].occuredAt | String | 発生日時 (`yyyy-MM-dd HH:mm:ss`) |
| dataList[].title | String | タイトル |
| dataList[].memo | String | 具体的状況 |
| dataList[].repairData[].repairOccuredAt | String | 修繕発生日時 |
| dataList[].repairData[].repairTitle | String | 修繕タイトル |
| dataList[].repairData[].repairMemo | String | 修繕内容 |

---

## 3.7 S3ファイルURL取得 (`/common/getS3FileUrl`)

### リクエスト
```json
{ "keys": ["file_key_001", "file_key_002"] }
```

### data[] フィールド
```json
{ "key": "file_key_001", "url": "https://s3.amazonaws.com/..." }
```

---

## 3.8 ビル情報追加 (`/common/addBuilding`)

### リクエスト
```json
{
  "udfBuildingId": "building_001",
  "buildingName": "テクサービル",
  "buildingBucket": "urn:adsk.wipprod:fs.file:xxx",
  "floorInfoList": [{
    "revitName": "Level 3",
    "apiName": "3F",
    "offsetUpper": "4000",
    "offsetLower": "0"
  }]
}
```

### レスポンス
```json
{ "code": 200, "msg": "ビル情報の追加が成功しました" }
```

---

## 3.9 ビル情報照会 (`/common/queryBuilding`)

### リクエスト
```json
{ "udfBuildingId": "building_001" }
```

### レスポンス
3.8と同構造（`buildingName`, `udfBuildingId`, `buildingBucket`, `floorInfoList[]`）

---

## 3.10 管理ロイド修繕履歴 (`/common/queryKanriRoidMaintenanceRecord`)

旧エンドポイント: `{Host}/datacenter/v1/sgs/query`

### リクエスト
```json
{
  "deviceId": "DEV-001",
  "date": "2024-01-15",   // yyyy-mm-dd (必須)
  "targetIds": [1, 2],    // 任意
  "datatype": 0           // 0:通常データ, 1:アラートデータ, 省略:全データ
}
```

### data[] フィールド
| フィールド | 型 | 説明 |
|-----------|-----|------|
| deviceName | String | デバイス名 |
| deviceId | String | デバイスID |
| platformIdentifyId | String | 外部システム連携ID |
| deviceTypeName | String | デバイスタイプ名 |
| messageId | String | メッセージID |
| rawData | String | 解析済みデータ |
| receive_ts | String | 受信タイムスタンプ（ms） |
| hashId | String | データユニークID |
| buildingInfo | String | ビル情報 |
| floorInfo | String | フロア情報 |
| projectInfo | String | プロジェクト情報 |
| spaceInfo | String | 部屋情報 |
| equipmentInfo | String | 資産情報 |
| dateKey | String | 日付（1日単位） |
| targetId | String | targetId情報 |

---

## 3.11 警報解除履歴 (`/common/queryCancelAlarmDevice`)

### リクエスト
```json
{ "udfBuildingId": "building_001" }
```

### data[] フィールド
3.4の異常デバイスと同構造（`alertTitle`の代わりに`alertCancelTitle`）

---

## 3.12 APゲートウェイステータス (`/common/apgateway/status`)

### リクエスト
```json
{
  "startTime": 1732060800000,
  "endTime": 1732147200000
}
```

### data[] フィールド
| フィールド | 型 | 説明 |
|-----------|-----|------|
| model | String | ゲートウェイモデル |
| imei | String | IMEI（ゲートウェイID） |
| mac | String | MACアドレス |
| address | String | 設置場所 |
| gps | String | GPS位置情報 |
| latestHeartbeatTs | Long | 最終ハートビート（ms） |
| onlineStatus | Integer | **0: オフライン, 1: オンライン** |
| imageUrl | String | ゲートウェイ画像URL（APIが返す場合） |

---

## 3.13 デバイスデータ照会 (`/common/device/queryDeviceData`)

**重要: リクエストボディは配列**

### リクエスト
```json
[{
  "deviceId": "4F025893",
  "startTime": 1700000000000,
  "endTime": 1700086400000
}]
```

- `startTime`/`endTime` 省略時: 最新データのみ返却
- 最大期間: **7日間**

### data フィールド（オブジェクト）
| フィールド | 型 | 説明 |
|-----------|-----|------|
| deviceId | String | デバイスID |
| deviceSn | String | デバイスSN |
| latestRawData | String | 最新RAWデータ（JSON文字列） |
| latestDataTime | **String** | 最新データ時間（ms、**文字列型**に注意） |
| typeUnit | String | 単位情報（カンマ区切り複数可） |
| dataValue | String/Number | データ値（カンマ区切り複数可） |
| imageUrl | String | センサー画像URL（APIが返す場合） |

---

## 3.14 デバイスコマンド送信 (`/common/device/sendCommand`)

**重要: リクエストボディは配列**

### リクエスト
```json
[{
  "imei": "123456789012345",
  "command": "{\"gpio\":1}"
}]
```

- `command`: JSON文字列化されたコマンドオブジェクト（`JSON.stringify()`必須）

---

## タイムスタンプ仕様

| 形式 | 説明 | 例 |
|------|------|-----|
| ミリ秒Long | API入力・出力の主要形式 | `1700000000000` |
| 文字列 | `latestDataTime`のみ文字列型 | `"1700000000000"` |
| yyyy-mm-dd | 日付のみの場合 | `"2024-01-15"` |
| yyyy-mm-dd HH:mm:ss | 日時文字列 | `"2024-01-15 14:30:00"` |
