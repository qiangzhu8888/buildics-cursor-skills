# BUILDICS® センサー仕様リファレンス

## センサー種別一覧

### 温度センサー
- **typeUnit判定キー**: `℃`, `°c`, `celsius`, `temp`, `度`
- **アイコン**: 🌡️
- **カラー**: `#FF6B6B`
- **dataValue例**: `"23.5"` (℃)
- **用途**: 室温・設備温度管理

### 湿度センサー
- **typeUnit判定キー**: `rh`, `humidity`, `湿度`, または単体の `%`
- **アイコン**: 💧
- **カラー**: `#4ECDC4`
- **dataValue例**: `"65.2"` (%)
- **用途**: 室内環境管理

### 温湿度複合センサー（マルチバリュー）
- **typeUnit例**: `"℃,%"` または `"℃,%,hPa"`
- **dataValue例**: `"23.5,65.2"` または `"23.5,65.2,1013.25"`
- **Dify AI分析**: 温度・湿度・WBGT（暑さ指数）を送信

### CO2センサー
- **typeUnit判定キー**: `ppm`, `co2`
- **アイコン**: 🌿
- **カラー**: `#95E1D3`
- **dataValue例**: `"650"` (ppm)
- **推奨アラートしきい値**: 800ppm超（換気必要）

### 気圧センサー
- **typeUnit判定キー**: `hpa`, `pa`, `pressure`, `気圧`
- **アイコン**: 🌪️
- **カラー**: `#A8E6CF`
- **dataValue例**: `"1013.25"` (hPa)

### 照度センサー
- **typeUnit判定キー**: `lx`, `lux`, `照度`
- **アイコン**: ☀️
- **カラー**: `#FFD93D`
- **dataValue例**: `"500"` (lux)

### 電力センサー
- **typeUnit判定キー**: `w`, `kw`, `a`, `v`, `kwh`（先頭一致も含む）
- **アイコン**: ⚡
- **カラー**: `#F7DC6F`
- **dataValue例**: `"1500"` (W)

---

## 濾水センサー（Water Flow/Filtration Sensor）

- **typeUnit判定キー**: `water`, `水`, `濾水`, `l/min`, `m3`
- **アイコン**: 💧
- **カラー**: `#00A8E1`
- **用途**: 水道・給排水・濾水量監視

### 濾水センサー API呼び出し例
```javascript
// 濾水センサーのデータ取得
const data = await callBuildicsApi('/common/device/queryDeviceData', [{
  deviceId: 'YOUR-DEVICE-ID',
  startTime: Date.now() - 7 * 24 * 60 * 60 * 1000,
  endTime: Date.now()
}]);

// dataValue と typeUnit の確認
console.log(data.dataValue);  // "125.5" (L/min)
console.log(data.typeUnit);   // "L/min"
```

### しきい値設定例（濾水センサー）
```
L/min:0:200, m3:0:1000
// 流量が0〜200L/min の正常範囲
```

---

## 漏水センサー（Water Leak Sensor）

**重要**: 濾水センサーとは別物。バイナリ（0/1）値で水の有無を検知。

- **typeUnit**: **空文字列**（`""`）
- **dataValue**: `0` = DRY（正常）/ `1` = WET（漏水検知）
- **アイコン**: `1`(WET)=🚨💦 / `0`(DRY)=🛡️💧
- **カラー**: `1`=`#FF4444` / `0`=`#00A8E1`
- **用途**: 床・配管周辺の漏水検知

### 漏水センサー判定コード
```javascript
const isLeakSensor = typeUnit === '' && (dataValue === 0 || dataValue === 1);
const isWet = dataValue === 1;
```

### Dify AI連携（漏水センサー分析）

漏水センサーのデータをDify AIに送る際の入力パラメータ:

```javascript
{
  place: '設置場所',                    // 例: "3階機械室"
  purpose: '漏水検知',                  // 監視目的
  latest_state: isWet ? 'WET' : 'DRY', // 現在状態
  last_change_timestamp: '2025-01-15T10:30:00Z',  // 最後の状態変化時刻
  now_timestamp: new Date().toISOString(),
  wet_events_last_24h: JSON.stringify([
    // { start: "ISO時刻", end: "ISO時刻", duration_minutes: 数値 }
  ]),
  total_wet_minutes_last_24h: '45',    // 過去24時間の合計湿潤時間（分）
  num_wet_events_last_24h: '3',        // 過去24時間のWETイベント数
  is_under_maintenance: 'NO',          // メンテナンス中フラグ
  time_context: '業務時間外',           // 時間帯コンテキスト
  notes_from_system: ''                // システムからのメモ
}
```

### 漏水センサー アラーム設定
```javascript
const NORMAL_THRESHOLD_MINUTES = 60;   // 60分以上DRYが続けば正常復帰
const leakStopDuration = 30;            // 30分DRYで漏水停止と判断
const alarmCommand = '{"gpio":1}';      // アラームコマンド
```

---

## APゲートウェイ仕様

### ゲートウェイ識別方法
IMEI、MACアドレス、モデル名で**部分一致**検索。

```
IMEI例:    123456789012345 (15桁)
MAC例:     AA:BB:CC:DD:EE:FF
モデル例:   GW-2024-Pro
```

### オンライン判定
```javascript
const isOnline = gateway.onlineStatus === 1;
// ハートビートから24時間以内を目安に確認
const lastHBAge = Date.now() - gateway.latestHeartbeatTs;
const isRecentlyOnline = lastHBAge < 24 * 60 * 60 * 1000;
```

---

## 画像設定方法

### 方法1: APIレスポンスに `imageUrl` を含める
```json
{ "deviceId": "YOUR-DEVICE-ID", "imageUrl": "https://example.com/sensor.jpg", ... }
```

### 方法2: LocalStorageで設定
```javascript
// ゲートウェイ画像
localStorage.setItem('gateway-image-{IMEI}', 'https://example.com/gateway.jpg');
// センサー画像
localStorage.setItem('device-image-{deviceId}', 'https://example.com/sensor.jpg');
```

---

## しきい値設定フォーマット

```
書式: 単位:下限:上限（カンマ区切りで複数指定）
例: ℃:10:28, %:40:70, ppm::800, L/min:0:200

- 下限のみ:  ℃:10:
- 上限のみ:  ppm::800
- 両方:     ℃:10:28
```

---

## 自動更新間隔

| 設定値 | 推奨シーン |
|--------|----------|
| なし | 手動確認 |
| 10秒 | リアルタイム監視 |
| 30秒（推奨） | 通常監視 |
| 1分 | 低頻度監視 |
| 2分 | 長時間監視 |
| 5分 | バックグラウンド |
| 10分 | 省電力モード |

---

## LINE通知設定

```javascript
// 通知設定
const lineConfig = {
  accessToken: 'YOUR_LINE_CHANNEL_ACCESS_TOKEN',
  targetId: 'YOUR_LINE_USER_OR_GROUP_ID',
  template: '【BUILDICS監視】{{summary}} ({{datetime}})',
  cooldownMs: 5 * 60 * 1000  // 5分間の再送防止
};

// LINE Messaging API 送信
async function sendLineNotification(message) {
  const url = lineConfig.corsProxy
    ? lineConfig.corsProxy + encodeURIComponent('https://api.line.me/v2/bot/message/push')
    : 'https://api.line.me/v2/bot/message/push';
  
  await fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer ' + lineConfig.accessToken
    },
    body: JSON.stringify({
      to: lineConfig.targetId,
      messages: [{ type: 'text', text: message }]
    })
  });
}
```

---

## config.json 設定ファイル形式

```json
{
  "buildics": {
    "baseUrl": "https://www.buildics.jp/api",
    "apiKey": "YOUR_BUILDICS_API_KEY"
  },
  "corsProxy": {
    "enabled": false,
    "url": "https://cors-anywhere.herokuapp.com/"
  },
  "dify": {
    "leakEndpoint": "YOUR_DIFY_ENDPOINT",
    "leakApiKey": "YOUR_DIFY_LEAK_SENSOR_API_KEY",
    "tempHumEndpoint": "YOUR_DIFY_ENDPOINT",
    "tempHumApiKey": "YOUR_DIFY_TEMP_HUMIDITY_SENSOR_API_KEY"
  }
}
```

---

## Cloudflare Workerプロキシ設定

```toml
# wrangler.toml
name = "buildics-api-proxy"
[vars]
BUILDICS_API_BASE = "https://www.buildics.jp/api"
DIFY_API_BASE = "YOUR_DIFY_BASE_URL"
```

ルーティング:
- `/buildics/*` → BUILDICS API（`X-API-KEY`ヘッダー）
- `/dify/*` → Dify API
- `/health` → ヘルスチェック

**注意**: Cloudflare Workerは`X-API-KEY`を使用するが、HTMLアプリは`Apikey`ヘッダーを使用。実際の環境に合わせること。
