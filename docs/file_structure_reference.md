# ファイル構造リファレンス

各ディレクトリと主要ファイルの役割を簡潔に整理します。記載されていないファイルやサブディレクトリは、今後の拡張用に予約されています。

## ルート直下
- `README.md`: アプリの概要と起動方法を日本語でまとめています。【F:README.md†L1-L18】
- `main.py`: Streamlit アプリをサブプロセスで起動するランチャースクリプトです。【F:main.py†L1-L7】
- `home.py`: アプリ共通の設定を読み込み、ホーム画面を構成します。【F:home.py†L1-L36】
- `log_util.py`: `logging` 設定を一元化し、`logger` をエクスポートします。【F:log_util.py†L1-L18】

## `app_utils/`
Streamlit UI から共通的に利用されるユーティリティ群です。
- `display_handler.py`: セクション見出しとサイドバーリンクを同期するためのヘルパー関数を提供します。【F:app_utils/display_handler.py†L1-L11】
- `file_handler.py`: `.spe` ファイル一覧のテーブル化やフォルダーツリー表示を行います。【F:app_utils/file_handler.py†L1-L48】
- `setting_handler.py`: ページ共通設定と JSON 設定ファイルの読み書きを担います。【F:app_utils/setting_handler.py†L6-L70】
- `writer.py`: 校正済みスペクトルを HDF5 に保存する `CalibrateSpectraWriter` を提供します。【F:app_utils/writer.py†L12-L76】
- `planck_thermo_emulator.json`: 保存先や読み込み先などのデフォルトパスを保持する設定ファイルです。

## `modules/`
解析ロジックとファイルフォーマット抽象化をまとめたディレクトリです。
- `color_pyrometer.py`: 強度比から温度を導出する二色法の数値解を実装しています。【F:modules/color_pyrometer.py†L1-L80】
- `figure_maker.py`: matplotlib のグローバル設定と代表的な描画ユーティリティを提供します。【F:modules/figure_maker.py†L1-L73】
- `histogram_fitter.py`: 温度分布のヒストグラムを解析し、複数モデルでフィットできるクラスです。【F:modules/histogram_fitter.py†L1-L160】
- `planck_fitter.py`: プランク分布モデルによるフィッティング処理を実装します。【F:modules/planck_fitter.py†L1-L28】
- `radiation_fitter.py`: 非対称ガウシアンによる輻射プロファイルのフィットを提供します。【F:modules/radiation_fitter.py†L1-L72】

### `modules/data_model/`
- `spectrum_data.py`: `.spe` と `.hdf` を透過的に扱うデータモデルで、フレームデータ取得や画像回転などを提供します。【F:modules/data_model/spectrum_data.py†L1-L240】

### `modules/file_format/`
- `HDF5.py`: HDF5 ファイルの読取・書込クラスと、部分取得を支援する `HDFDataFetcher` を提供します。【F:modules/file_format/HDF5.py†L1-L240】
- `spe_wrapper.py`: `read_spe` ベースのラッパーで、フレームデータや XML メタデータを簡便に取得できるようにします。【F:modules/file_format/spe_wrapper.py†L1-L63】
- `read_spe.py` / `lightfield_csv_wrapper.py` / `HDF5.py`: 外部フォーマットとの連携を支える補助ライブラリです。

## `pages/`
Streamlit マルチページ構成の各画面を収めています。
- `calibrate_spectra.py`: 校正ワークフローを UI 化し、HDF5 出力までを担当します。【F:pages/calibrate_spectra.py†L1-L148】
- `fit_by_planck.py`: 校正済みスペクトルを対象に温度フィットと可視化を行います。【F:pages/fit_by_planck.py†L1-L192】
- `calc_by_2color.py`: 二色法解析・Planck フィット比較・バッチ処理をまとめたページです。【F:pages/calc_by_2color.py†L1-L320】
- `confirm_log.py`: 今後のログ閲覧機能のために確保されたプレースホルダです。【F:pages/confirm_log.py†L1-L1】
- `set_folder.py`: 設定フォルダ管理の拡張用プレースホルダです。【F:pages/set_folder.py†L1-L7】

## `docs/`
ドキュメント類を格納するディレクトリです。
- `overview.md`: 既存のアプリ概要とページ説明がまとまっています。【F:docs/overview.md†L1-L38】
- `architecture_overview.md`: このファイルでアプリのレイヤ構成とデータフローを説明します。【F:docs/architecture_overview.md†L1-L33】
- `file_structure_reference.md`: 本ドキュメントです。
