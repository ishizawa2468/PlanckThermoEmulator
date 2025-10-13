# アーキテクチャ概要

## 全体像
Planck ThermoEmulator は Streamlit で構築されたマルチページ構成のアプリケーションであり、露光スペクトルから温度を推定するための一連のワークフローを提供します。アプリは `home.py` を玄関口として起動し、共通のページ設定やサイドバーを `app_utils.setting_handler` で初期化したうえで各ページへ誘導します。【F:home.py†L1-L36】【F:app_utils/setting_handler.py†L6-L37】

## プレゼンテーション層
- **ホームページ**: ユーザーにアプリの目的と各ページの役割を提示します。【F:home.py†L21-L35】
- **校正ページ (`pages/calibrate_spectra.py`)**: `.spe` 露光データのメタデータ表示、校正パラメータ入力、校正結果の HDF5 出力を司ります。Streamlit UI コンポーネントと `CalibrateSpectraWriter` を組み合わせて校正処理を実行します。【F:pages/calibrate_spectra.py†L1-L148】【F:app_utils/writer.py†L12-L76】
- **Planck フィットページ (`pages/fit_by_planck.py`)**: 校正済みスペクトルから温度分布を推定し、結果を可視化します。しきい値によるピクセル選別や波長帯域の指定など、分析ワークフローを UI で誘導します。【F:pages/fit_by_planck.py†L1-L162】【F:pages/fit_by_planck.py†L162-L192】
- **二色法ページ (`pages/calc_by_2color.py`)**: 任意のフレーム・位置について Planck フィットとの比較やバッチ解析を提供します。強度比から温度を計算する `ColorPyrometer` とヒストグラム解析を組み合わせています。【F:pages/calc_by_2color.py†L1-L197】【F:pages/calc_by_2color.py†L197-L320】
- **補助ページ**: `pages/confirm_log.py` と `pages/set_folder.py` は将来拡張のためのプレースホルダです。【F:pages/confirm_log.py†L1-L1】【F:pages/set_folder.py†L1-L7】

`app_utils/display_handler.display_title_with_link` によりページ内セクションとサイドバー内リンクが同期され、長いページでもナビゲーションが容易になっています。【F:app_utils/display_handler.py†L1-L11】

## ドメインロジック層
- **スペクトルデータ抽象化**: `SpectrumData` が `.spe` と `.hdf` の差異を吸収し、フレーム取得・形状情報・波長配列などを単一インターフェイスで提供します。Streamlit での進捗表示や画像回転などのユーティリティも含みます。【F:modules/data_model/spectrum_data.py†L1-L157】【F:modules/data_model/spectrum_data.py†L157-L240】
- **フィットアルゴリズム**: `PlanckFitter` がプランク関数フィット、`ColorPyrometer` が強度比からの温度計算、`HistogramFitter` が温度分布の統計解析、`RadiationFitter` が非対称ガウシアンフィットを担います。【F:modules/planck_fitter.py†L1-L28】【F:modules/color_pyrometer.py†L1-L80】【F:modules/histogram_fitter.py†L1-L120】【F:modules/radiation_fitter.py†L1-L72】
- **可視化補助**: `modules/figure_maker.py` が matplotlib の共通スタイル設定と代表的な描画関数を提供し、UI からのグラフ生成を支援します。【F:modules/figure_maker.py†L1-L73】

## データアクセス層
- **ファイルフォーマット抽象化**: `modules/file_format` には HDF5 と SPE を扱うラッパーがあり、データセット列挙・部分読み出し・XML メタデータ抽出などをサポートします。【F:modules/file_format/HDF5.py†L1-L192】【F:modules/file_format/HDF5.py†L192-L240】【F:modules/file_format/spe_wrapper.py†L1-L63】
- **入出力ユーティリティ**: `app_utils/file_handler` は `.spe` ファイルリストの集計やフォルダーツリー表示など、ユーザーがパスを指定する際の補助機能を提供します。【F:app_utils/file_handler.py†L1-L48】
- **校正出力ライター**: `CalibrateSpectraWriter` が元データとランプ・フィルター応答を組み合わせて校正済みスペクトルを HDF5 に書き出します。【F:app_utils/writer.py†L12-L76】

## 共有サービス
- **設定管理**: `app_utils/setting_handler.Setting` が JSON 設定ファイルを読み書きし、保存フォルダなどのパスを永続化します。【F:app_utils/setting_handler.py†L39-L70】
- **ロギング**: `log_util.logger` をアプリ全体で共有し、コンソールと `app.log` へログを出力します。【F:log_util.py†L1-L18】

## 実行パス
コマンドラインから `python main.py` を実行すると Streamlit が `home.py` を起動し、ブラウザでアプリが表示されます。`main.py` はサブプロセスで `streamlit run` を呼び出すシンプルなランチャーです。【F:main.py†L1-L7】
