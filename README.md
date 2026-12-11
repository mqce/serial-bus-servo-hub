# Serial bus servo hub

![PCB 3D top](images/pcb-top.png)

Feetech SCS/STS 系シリアルバスサーボ向けに、**電源分配**と**半二重 UART バッファ**を 1 枚にまとめた基板です。
J1 のターミナルから入れた 6–9 V をサーボへ供給し、LDL1117 で作った 5 V を MCU 側へ出します。
ESP32 などの MCU とは 5 ピンヘッダでつなぎます。

基板サイズは **36 × 30 mm**（2 層、板厚 1.6 mm）。四隅に M2 取付穴（φ 2.2 mm）があります。

## 機能概要

| ブロック | 内容 |
|---|---|
| 電源入力 | J1 KF301-5.0-2P（シルク `+6-9V` / `GND`） |
| 逆接保護 | Q1 AO4407A。入力は VIN_DC、サーボ電源は VSERVO |
| サーボ電源 | VSERVO。TVS（SMBJ10A）と 470 µF / 25 V バルク（C5） |
| 5 V | U1 LDL1117S50R で VSERVO から 5V_REG。D1 B5819W 経由で J2 の 5V（5V_MCU） |
| 半二重 | U2 SN74LVC1G126（TX）＋ U3 SN74LVC1G125（RX）＋ Q2 MMBT3906 による方向切替 |
| サーボ I/F | J3 / J4 A2505WV-3P（SDATA / VSERVO / GND） |
| MCU I/F | J2 2.54 mm 1×5（5V / 3V3 / GND / RX / TX） |
| 信号保護 | D3 PESD5V0S1BA（SDATA） |

## コネクタピン配置

### J2（MCU、ピン 1 = 角パッド側）

| Pin | シルク | ネット | 接続先 |
|---|---|---|---|
| 1 | 5V | `5V_MCU` | MCU の 5 V 入力（あれば） |
| 2 | 3V3 | `3V3` | **MCU の I/O 電圧（必須）**。バッファ電源 |
| 3 | GND | `GND` | GND |
| 4 | RX | `MCU_RX` | MCU の UART RX |
| 5 | TX | `MCU_TX` | MCU の UART TX |

- `3V3` には必ず MCU 側の 3.3 V を入れてください。バッファはこの電圧で動きます。
- シルクの `RX` / `TX` は、MCU の RX / TX をそのまま挿す向きです。

### J3 / J4（サーボ、A2505WV-3P）

シルクは左から `D` / `V` / `G` です。

| Pin | シルク | ネット | 備考 |
|---|---|---|---|
| 1 | D | `SDATA` | 半二重データ |
| 2 | V | `VSERVO` | サーボ電源 |
| 3 | G | `GND` | |

### J1（電源入力）

| Pin | シルク | ネット |
|---|---|---|
| 1 | +6-9V | `VIN_DC` |
| 2 | GND | `GND` |

## 仕様

| 項目 | 内容 |
|---|---|
| 外形 | 36.0 × 30.0 mm、2 層、1.6 mm |
| 取付穴 | M2 × 4（四隅、穴径 2.2 mm） |
| 入力 | 6–9 V（J1） |
| サーボ出力 | A2505WV-3P × 2 |
| MCU | 2.54 mm 1×5 ピンヘッダ |
| 保護 | SMBJ10A（VSERVO）、SDATA 用 ESD（PESD5V0S1BA） |
| バルク | 470 µF / 25 V THT（`C5`、手実装） |

## リポジトリ構成

```
serial-bus-servo-hub.kicad_pro / .kicad_sch / .kicad_pcb / .kicad_dru
fp-lib-table / sym-lib-table
libs/           LCSC 由来のシンボル・フットプリント・3D
fab/            JLCPCB 発注用一式と回路図・基板 PDF
images/         PCB 画像
```

KiCad 10 で `serial-bus-servo-hub.kicad_pro` を開いてください。標準ライブラリの取付穴と C5 の 3D モデルには KiCad 10 公式ライブラリが必要です。

## JLCPCB 発注

`fab/` に必要なファイルがあります。

| ファイル | 用途 |
|---|---|
| `serial-bus-servo-hub-JLCPCB.zip` | Gerber + drill |
| `serial-bus-servo-hub-BOM-JLCPCB.csv` | 部品表（LCSC） |
| `serial-bus-servo-hub-CPL-JLCPCB.csv` | 座標・回転 |

1. [jlcpcb.com/quote](https://jlcpcb.com/quote) に zip をアップロード
2. PCB Assembly を有効化し、BOM / CPL をアップロード
3. 配置プレビューで向きを確認してから注文

次は **手実装**（BOM / CPL 対象外）です。

- 取付穴
- `J1` KF301-5.0-2P
- `J2` 1×5 ピンヘッダ
- `J3` / `J4` A2505WV-3P
- 電解 `C5`（470 µF / 25 V）

## 画像

| ファイル | 内容 |
|---|---|
| [`images/pcb-iso.png`](images/pcb-iso.png) | 3D 斜め |
| [`images/pcb-top.png`](images/pcb-top.png) | 3D 上面 |
| [`images/pcb-layers-top.png`](images/pcb-layers-top.png) | 2D レイヤー上面 |
