# 議事録作成ツール (Gijiroku)

Google Cloud Speech-to-Text V2 (Chirp 3) を使った、話者識別付き文字起こしツールです。

## 機能

- 音声ファイル（m4a, mp3）を自動で前処理（mp3変換・無音除去）
- 10分を超える音声は自動分割（長い音声で Chirp 3 の出力がループする問題を避けるため）
- 話者識別（ダイアライゼーション）付きで文字起こし
- フォルダ指定で一括処理
- パート別・結合済みの両方の結果を出力

## 必要なもの

### システム要件

- Python 3.10+
- ffmpeg

### Python パッケージ

```bash
pip install google-cloud-speech google-cloud-storage
```

### Google Cloud セットアップ

1. [Google Cloud Console](https://console.cloud.google.com/) でプロジェクトを作成
2. Speech-to-Text API を有効化
3. Cloud Storage バケットを作成
4. 認証の設定（以下のいずれか）:
   - `gcloud auth application-default login` を実行
   - サービスアカウントキーを作成し、環境変数を設定:
     ```bash
     export GOOGLE_APPLICATION_CREDENTIALS="/path/to/key.json"
     ```

### 環境変数の設定

プロジェクトIDとバケット名は環境変数から読み込みます。コードを書き換える必要はありません。

**方法1: `.env` ファイル（推奨・最初の1回だけ）**

`transcribe_test.py` と同じフォルダに `.env` という名前のファイルを作ります。次回からは自動で読み込まれます。

```
GCP_PROJECT_ID=your-project-id
GCS_BUCKET_NAME=your-bucket-name
```

`.env` は `.gitignore` の対象なので、GitHub には公開されません。別のPCで使うときは作り直してください。

**方法2: シェルで設定**

```bash
export GCP_PROJECT_ID="your-project-id"
export GCS_BUCKET_NAME="your-bucket-name"
```

両方ある場合はシェルの設定が優先されます。未設定のまま実行すると、設定方法を表示して終了します。

**値が分からなくなったとき**

```bash
gcloud projects list                                   # プロジェクトID
gcloud storage buckets list --project=your-project-id  # バケット名
```

リージョンを変える場合は、`transcribe_test.py` 内の `REGION` を変更してください。

## 使い方

### 一括処理（推奨）

フォルダに音声ファイルを入れて実行するだけ:

```bash
# フォルダを作って音声ファイルを配置
mkdir meeting_20260402
cp 会議録音.m4a meeting_20260402/

# 一括処理
python run.py meeting_20260402/
```

#### オプション

```bash
# 中間ファイル（最適化済みmp3）を残す
python run.py meeting_20260402/ --keep-intermediate

# 1パートの最大分数を変更（デフォルト: 10分）
python run.py meeting_20260402/ --max-minutes 5
```

### 個別実行

前処理と文字起こしを別々に実行することもできます:

```bash
# Step 1: 前処理（mp3変換・無音除去・分割）
python divide_voice.py 会議録音.m4a -o output_dir/

# Step 2: 文字起こし
python transcribe_test.py output_dir/会議録音_optimized.mp3
```

## 出力ファイル

```
meeting_20260402/
├── 会議録音.m4a                              # 元の音声（そのまま）
├── 会議録音_result.txt                       # 結合済みの文字起こし結果
├── 会議録音_optimized_part1_result.txt       # パート1の結果
└── 会議録音_optimized_part2_result.txt       # パート2の結果
```

## 処理フロー

```
音声ファイル (m4a/mp3)
  ↓
前処理 (divide_voice.py)
  ├── mp3 に変換
  ├── 無音部分を除去 (1秒以上の無音, -40dB以下)
  └── 10分超なら自動分割
  ↓
文字起こし (transcribe_test.py)
  ├── GCS にアップロード
  ├── Chirp 3 で話者識別付き文字起こし
  ├── GCS の音声を自動削除（文字起こし失敗時も）
  └── 結果をテキスト保存
  ↓
結合・整理 (run.py)
  ├── パート別結果を結合
  └── 中間ファイルを削除
```

## 料金目安

- **Speech-to-Text**: $0.016/分
- **Cloud Storage**: 5GB まで無料（米国リージョン）
- 1.5時間の会議 → 最大約1.44ドル（無音除去で短くなった分だけ安くなります）

## ファイル構成

| ファイル | 説明 |
|---|---|
| `run.py` | 一括処理パイプライン |
| `divide_voice.py` | 音声前処理（変換・無音除去・分割） |
| `transcribe_test.py` | 話者識別付き文字起こし |
| `README.md` | このファイル |

## 注意事項

- Cloud Storage にアップロードした音声は、文字起こしの後に自動で削除します（失敗時も）。削除するのは今回アップロードしたファイルだけで、手元の元音声は消えません
- 自動削除に失敗した場合は警告を表示し、文字起こし結果は保存します。警告が出たら、残った音声を手動で削除してください
- Chirp 3 は限定プレビューの場合があります。利用できない場合は `model="chirp_2"` に変更してください
- m4a 形式は Chirp 3 で正しく認識されない場合があるため、mp3 に変換して処理しています
- 長時間音声は分割して処理するため、パート境界で発話が途切れる場合があります