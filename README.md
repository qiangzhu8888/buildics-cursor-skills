# BUILDICS® Cursor Skills

[BUILDICS®](https://www.buildics.jp) IoTプラットフォームのAPI・センサー仕様を使った開発を
Cursor AIエージェントがサポートするためのスキル集です。

## 含まれるスキル

| スキル | 説明 |
|--------|------|
| [buildics-api](./buildics-api/) | BUILDICS REST API呼び出し、センサー種別判定、ゲートウェイ監視、Dify AI連携、CORSプロキシ設定 |

## 動作確認済み環境

- Cursor v0.45以上
- Windows / macOS / Linux

---

## インストール方法

### 方法1: git clone（推奨）

```bash
# スキルディレクトリへ移動
cd ~/.cursor/skills/

# このリポジトリをクローン（または1スキルだけ取得）
git clone https://github.com/YOUR_GITHUB_USERNAME/buildics-cursor-skills.git temp
cp -r temp/buildics-api ./buildics-api
rm -rf temp
```

Windows（PowerShell）の場合：

```powershell
# スキルディレクトリへ移動
cd "$env:USERPROFILE\.cursor\skills"

# クローンしてコピー
git clone https://github.com/YOUR_GITHUB_USERNAME/buildics-cursor-skills.git temp
Copy-Item -Recurse temp\buildics-api .\buildics-api
Remove-Item -Recurse -Force temp
```

### 方法2: 手動ダウンロード

1. このリポジトリの `buildics-api/` フォルダをダウンロード
2. `~/.cursor/skills/buildics-api/` に配置

### インストール後

Cursor を再起動すると、エージェントがスキルを自動認識します。

---

## 使い方

インストール後、Cursor のチャットで以下のように話しかけるだけでスキルが自動適用されます：

```
「BUILDICS APIでゲートウェイの状態を確認するコードを書いて」
「センサーデータを取得して温度・湿度を表示するダッシュボードを作って」
「漏水センサーが検知したらLINE通知するアプリを作って」
```

---

## 設定

BUILDICS API Key は各自の管理画面から取得し、コード内の `YOUR_BUILDICS_API_KEY` と置き換えてください。

Dify AI連携を使う場合は、`YOUR_DIFY_ENDPOINT` と `YOUR_DIFY_API_KEY` を設定してください。

---

## ファイル構成

```
buildics-api/
├── SKILL.md          # メインスキル（API呼び出し・センサー判定ロジック）
├── api-reference.md  # 全エンドポイント詳細リファレンス
└── sensor-spec.md    # センサー種別仕様・しきい値・通知設定
```

---

## ライセンス

MIT License

---

## 関連リンク

- [BUILDICS® 公式サイト](https://www.buildics.jp)
- [Cursor 公式サイト](https://cursor.sh)
