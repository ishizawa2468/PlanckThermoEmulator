# HDFファイル仕様（移行前提の整理）

本ドキュメントは、**PlanckThermoEmulator リポジトリで現在利用されている HDF（HDF5）構造**と、
そこから推定できるドメイン仕様をまとめたものです。
別リポジトリで機能として切り出すことを前提に、
**入力・出力のデータ契約（パス、形状、意味）**に焦点を当てています。

## 参照ソース（コード上の根拠）
- HDF読み書きの基盤: `modules/file_format/HDF5.py`
- 校正スペクトル書き込み: `app_utils/writer.py` (`CalibrateSpectraWriter.output_to_hdf5`)
- 校正スペクトル読み込み: `modules/data_model/spectrum_data.py`
- 温度分布の書き込み: `pages/fit_by_planck.py`

---

## 1. 校正スペクトルHDF（`*_calib.hdf`）

### 生成処理
- `CalibrateSpectraWriter.output_to_hdf5` が作成。
- `HDF5Writer` を呼び出し後に、実際の書き込みは `h5py` で実施。

### パス構造（必須）
```
/entry
  /wavelength_arr          (1D, float)  波長配列 [nm]
  /calibrated_spectra       (3D, float)  校正済みスペクトル
```

### データ形状
- `calibrated_spectra`: **(frame, position, wavelength)**
  - `frame`: 時間フレーム
  - `position`: 位置ピクセル
  - `wavelength`: 波長ピクセル

### 利用箇所
- `SpectrumData` は `calibrated_spectra` を検索して読み込み。
- 波長配列は `wavelength_arr` を参照。

---

## 2. 温度分布HDF（`*_dist.hdf`）

### 生成処理
- `fit_by_planck.py` で Planck フィッティング結果を書き込み。

### パス構造（必須）
```
/entry
  /value
    /T                      (2D, float) 温度分布
    /scale                  (2D, float) Planck係数
  /error
    /T                      (2D, float) 温度誤差
    /scale                  (2D, float) 係数誤差
  /spe
    /2d_max_intensity        (2D, float) 参照用最大強度マップ（任意）
```

### データ形状
- `T`, `scale`, `T_err`, `scale_err`: **(frame, position)**
- `2d_max_intensity`: **(frame, position)**
  - Raw `.spe` から抽出した最大強度配列（参照用）

---

## 3. HDF共通仕様（I/O）

### 拡張子
- 対応拡張子: `.hdf5`, `.hdf`, `.h5`, `.nxs`
- ただし `SpectrumData` の分岐は `.hdf` を前提（他拡張子の読み込みは要注意）

### パス検索
- `HDF5Reader.search_data_path(query)` は**部分一致**検索。
- 同名が複数存在する場合は例外。

---

## 4. 推定ドメイン仕様（観測〜解析フロー）

1. **Raw露光データ（`.spe`）**
   - 2Dスペクトル（`position × wavelength`）を持つ。
   - フレーム単位で時間変化を記録。

2. **校正処理**
   - ランプスペクトル + フィルタ応答（上/下）を使い補正。
   - `calibration_image = lamp_image / filter_image` により校正係数を生成。
   - フレームごとに校正係数を掛け合わせて `calibrated_spectra` を作成。

3. **温度推定（Planckフィット）**
   - 指定波長範囲で `(frame, position)` ごとにフィット。
   - 出力は温度 `T` と係数 `scale`、および誤差。
   - 参照用に Raw データ由来の `2d_max_intensity` を保存可能。

---

## 5. 移行時のインターフェース契約（推奨）

別リポジトリへ移行する際は、以下を**最小限の契約**として固定することを推奨します。

- **校正スペクトル HDF**
  - `/entry/wavelength_arr` : 1D float
  - `/entry/calibrated_spectra` : 3D float (frame, position, wavelength)

- **温度分布 HDF**
  - `/entry/value/T` : 2D float (frame, position)
  - `/entry/value/scale` : 2D float (frame, position)
  - `/entry/error/T` : 2D float (frame, position)
  - `/entry/error/scale` : 2D float (frame, position)
  - `/entry/spe/2d_max_intensity` : 2D float (frame, position, optional)

また、`search_data_path` が部分一致であるため、
**データパス名の一意性（重複しない命名）**を守る必要があります。
