
---

# Tang Primer 20K (GW2A-18) RISC-V Linux + Ethernet + HTTP サーバ構築 技術記録

## 1. 環境設計と WSL2 の採用経緯・要件

### なぜ WSL2 + Windows (MSYS2) のハイブリッド構成にしたか

* **ビルド系（WSL2 Ubuntu）**: LiteX、SpinalHDL (`sbt`)、Gowin Linux CLI (`gw_sh`)、Buildroot はいずれも Linux ネイティブ環境（POSIX パス、シンボリックリンク、大文字小文字区別、大量のファイル I/O）を前提としている。Windows ネイティブでは Buildroot が動作せず、LiteX も依存関係で破綻しやすい。
* **実機接続系（Windows MSYS2 + Tera Term）**: FPGA 書き込み（USB-JTAG）とシリアル通信（USB-UART）を WSL2 へ渡すには `usbipd-win` によるアタッチ操作とドライバ競合管理が都度発生する。成果物（`.fs`）のみを Windows 側から `//wsl.localhost/...` 経由で直接参照し、書き込みとターミナル接続を Windows 側に分離する構成が最も安定する。

### 使用可能な WSL2 の要件と確認コマンド

新環境では作業開始前に以下を実行し、条件を満たしているか確認する。

```bash
lsb_release -a; echo "---"; uname -rm; echo "---"; python3 --version; echo "---"; df -h ~; echo "---"; free -h; echo "---"; curl -Is https://github.com | head -n 1

```

* **WSL バージョン**: `uname -rm` に `microsoft-standard-WSL2` が含まれること（WSL1 はシステムコール互換・I/O 性能ともに Buildroot 不可）。
* **作業ディレクトリ**: `/mnt/c/...` ではなく、必ず **Linux 側 ext4 ファイルシステム（`~/` 配下）** で作業すること（`/mnt/c` は極端に低速かつ権限・symlink が壊れる）。
* **空き容量**: 最低 20 GB 以上（Buildroot ビルド成果物・ツールチェーン・Gowin IDE で消費）。
* **メモリ**: 8 GB 以上推奨（Gowin 合成・`sbt`・Buildroot 並列ビルド用）。
* **ネットワーク**: GitHub / PyPI / Scala `sbt` リポジトリへ HTTPS 疎通できること。

---

## 2. CPU コアの選定理由

Tang Primer 20K に搭載されている Gowin GW2A-18 のリソース上限は **20,736 LUT4 / 46 BSRAM** であり、MMU 搭載の Linux 対応 RISC-V コアを収めるには極めて制約が厳しい。

* **選定コア**: **VexRiscv-SMP**（`rv32ima` / `ilp32`、圧縮命令 C・FPU なし）
* **理由**: Rocket Chip 等の汎用 RISC-V コアは 20K LUT4 に収まらない。SpinalHDL 製の VexRiscv はパイプライン構成やキャッシュ容量を細かく削減でき、Sv32 MMU・OpenSBI・Linux カーネルの動作実績が LiteX (`linux-on-litex-vexriscv`) に標準統合されているため、20K クラス FPGA での Linux 稼働において最適解となる。

---

## 3. Windows 側環境構築（MSYS2 + `openFPGALoader` + Zadig）

### MSYS2 UCRT64 への `openFPGALoader` 導入

MSYS2 UCRT64 シェルで以下を実行する。

```bash
pacman -Syu
pacman -S mingw-w64-ucrt-x86_64-openFPGALoader
openFPGALoader --version

```

### 事象：`openFPGALoader -b tangprimer20k --detect` がデバイスを認識しない

* **原因**: Tang Primer 20K Dock のオンボード USB-JTAG/UART 変換器（FT2232H 等）は Windows 側で 2 つのインターフェース（Interface 0: JTAG、Interface 1: UART）として認識され、標準では両方に FTDI 仮想ドライバ（`FTDIBUS`）が割り当てられる。`openFPGALoader` は `libusb` 経由で直接アクセスするため、`FTDIBUS` のままでは接続できない。
* **解決方法（Zadig によるドライバ置換）**:
1. Tang Primer 20K Dock を PC に接続し、**Zadig** を起動する。
2. メニュー `Options` → `List All Devices` にチェックを入れる。
3. プルダウンから **JTAG 側（Interface 0）**（例：`Dual RS232-HS (Interface 0)` / `JTAG Debugger (Interface 0)`）を選択する。
4. ドライバを **`FTDIBUS` → `WinUSB`** に変更し、`Replace Driver` を実行する。
* **注意**: **Interface 1（UART 側）は変更しないこと**（COM ポートとして Tera Term が使用するため `FTDIBUS` のまま維持する）。


5. MSYS2 上で以下を実行し、GW2A-18 が検出されることを確認する。



```bash
openFPGALoader --scan-usb
openFPGALoader -b tangprimer20k --detect

```

---

## 4. WSL2 側ツールチェーン構築と発生事象の解決

### 4.1 Gowin Education IDE の配置と `libfreetype` 競合の解決

Gowin 公式サイトから取得した Linux 版アーカイブ（`Gowin_V1.9.11.03_Education_Linux.tar.gz`）を展開する。

```bash
mkdir -p ~/Gowin
tar -xzf /mnt/c/Users/<User>/Downloads/Gowin_V1.9.11.03_Education_Linux.tar.gz -C ~/Gowin
echo 'export PATH="$HOME/Gowin/IDE/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
which gw_sh

```

* **事象**: `gw_sh` 実行時、Gowin 同梱の古い `libfreetype.so*` が Ubuntu 側のシステムライブラリと競合し起動に失敗する。
* **解決方法**: 同梱 `libfreetype.so*` を退避し、ホスト側のライブラリを参照させる。

```bash
mkdir -p ~/Gowin/IDE/lib_backup
mv ~/Gowin/IDE/lib/libfreetype.so* ~/Gowin/IDE/lib_backup/
ldd $(which gw_sh) | grep "not found" || echo "OK: no missing libs"

```

### 4.2 事象：`gw_sh` が X11 (`xcb`) を開こうとしてディスプレイ初期化エラーになる

* **原因**: `gw_sh` は CLI ツールでありながら内部で Qt を初期化しており、デフォルトで X11 (`xcb`) プラグインを読み込もうとする。ヘッドレス WSL2 環境では XCB 系ライブラリ不足およびディスプレイ未設定により終了する。
* **解決方法**: 環境変数 `QT_QPA_PLATFORM=minimal` を設定して永続化する。

```bash
echo 'export QT_QPA_PLATFORM=minimal' >> ~/.bashrc
source ~/.bashrc
echo "exit" | gw_sh
echo $?   # 0 であることを確認

```

### 4.3 Python 3.12 仮想環境（`uv`）・LiteX・RISC-V GCC の導入

Ubuntu 側の新 Python バージョンや PEP 668（システム Python への pip 制限）との衝突を避けるため、`uv` で Python 3.12 専用の仮想環境を構築する。

```bash
sudo apt update && sudo apt install -y \
  build-essential git wget curl meson ninja-build device-tree-compiler gcc-riscv64-unknown-elf

# uv インストールと Python 3.12 仮想環境構築
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
mkdir -p ~/fpga && cd ~/fpga
uv venv --python 3.12 --seed litex-venv
echo 'source "$HOME/fpga/litex-venv/bin/activate"' >> ~/.bashrc
source ~/.bashrc

# LiteX 本体と linux-on-litex-vexriscv の取得
wget https://raw.githubusercontent.com/enjoy-digital/litex/master/litex_setup.py
chmod +x litex_setup.py
./litex_setup.py --init --install --config=standard
git clone https://github.com/litex-hub/linux-on-litex-vexriscv.git

```

### 4.4 事象：VexRiscv Verilog 生成時に Java / `sbt` 不足で失敗

* **原因**: `linux-on-litex-vexriscv` のビルド時、指定された構成の VexRiscv-SMP Verilog を SpinalHDL から生成するために JDK と Scala `sbt` が必要になる。
* **解決方法**: OpenJDK 17 と公式リポジトリから `sbt` を導入する。

```bash
sudo apt update && sudo apt install -y openjdk-17-jdk-headless curl gnupg
sudo mkdir -p /etc/apt/keyrings
curl -fsSL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" \
  | sudo gpg --dearmor -o /etc/apt/keyrings/scalasbt-release.gpg
echo "deb [signed-by=/etc/apt/keyrings/scalasbt-release.gpg] https://repo.scala-sbt.org/scalasbt/debian all main" \
  | sudo tee /etc/apt/sources.list.d/sbt.list
sudo apt update && sudo apt install -y sbt
java -version && sbt --version

```

---

## 5. Ethernet 有効化と BSRAM 節約（`RP0006` 回避）

### 発生した事象と根本原因

* **事象**: `boards.py` で Ethernet（`with_ethernet=True`）を有効化してビルドすると、Gowin 合成時に以下のロジック超過エラーで失敗する。
`ERROR (RP0006) : The number(40187(37376 LUTs, ...)) of logic in the design exceeds the resource limit(20736) of current device`
* **根本原因（32 KiB の境界）**:
* GW2A-18 の BSRAM は **46 個** が上限。
* BIOS ROM の実使用量が **32 KiB (`0x8000`) を 1 バイトでも超える**と、合成ツールは次の 2 のべき乗である **64 KiB（BSRAM 32 個）** を確保する。
* Ethernet を有効化すると BIOS に TFTP ネットブート機能（`libliteeth` 約 8.2 KiB）が自動リンクされ、BIOS が **47.24 KiB** に肥大化。ここに LiteEth の送受信バッファ用 BSRAM が加わることで 46 個を突破し、溢れた RAM が LUT（SSRAM）へ強制展開されて LUT 数が約 40,000 に膨張する。



### 解決方法（VSCode 編集箇所の補足を含む 3 ファイル変更）

BIOS を **32.00 KiB 以下** に抑え込めば、BIOS 用の BSRAM 消費が **32 個 → 16 個（-16 個）** へ半減し、Ethernet 込みでも 46 BSRAM 以内に収まる。Linux カーネルは `rv32.dtb` の `mac@`（`litex,liteeth`）経由で直接 Ethernet を制御するため、BIOS 側のネットブートとコンソールを削除しても Linux 側の通信機能には影響しない。

1. **`~/fpga/linux-on-litex-vexriscv/boards.py`（VSCode 編集箇所）**
`Sipeed_tang_primer_20k` クラスで Ethernet を有効化する。
```python
class Sipeed_tang_primer_20k(Board):
    soc_kwargs = {
        "l2_size"       : 512,
        "with_ethernet" : True,
    }
    soc_capabilities = {
        # 既存の capabilities に "ethernet" を追加
        "serial",
        "sdcard",
        "ethernet",
    }

```


※`boards.py` 側に `"bios_console": "disable"` を書いても `make.py` 側の固定値で上書きされるため効果がない。
2. **`~/fpga/linux-on-litex-vexriscv/make.py`（VSCode 編集箇所）**
`Builder(...)` 呼び出し（406 行目付近）の `bios_console` を `"lite"` から **`"disable"`** に変更する（これにより BIOS が 47.24 KiB → 37.72 KiB へ削減）。
```python
builder = Builder(soc,
    output_dir   = os.path.join("build", board_name),
    bios_console = "disable",
    csr_json     = os.path.join(build_dir, "csr.json"),
    csr_csv      = os.path.join(build_dir, "csr.csv")
)

```


3. **`~/fpga/litex/litex/soc/software/bios/main.c`（コマンド編集）**
BIOS から TFTP ネットブート（`CSR_ETHMAC_BASE`）の呼び出しを除外する。`#ifdef` だけでなく `defined(CSR_ETHMAC_BASE)` 形式も残っているため両方を無効化する（これにより BIOS が **31.28 KiB** まで削減）。
```bash
BIOS_MAIN="$HOME/fpga/litex/litex/soc/software/bios/main.c"
cp "$BIOS_MAIN" "${BIOS_MAIN}.bak"
sed -i 's/#ifdef CSR_ETHMAC_BASE/#if 0 \/\/ CSR_ETHMAC_BASE/g' "$BIOS_MAIN"
sed -i 's/defined(CSR_ETHMAC_BASE)/0/g' "$BIOS_MAIN"

```



### ビルド実行と検証

```bash
cd ~/fpga/linux-on-litex-vexriscv
./make.py --board=sipeed_tang_primer_20k --toolchain=gowin --build

```

* `ROM usage: 31.28KiB`（32.00 KiB 以下）であること、および以下で BSRAM 使用率と DTB 内の `liteeth` ノードを確認する。

```bash
grep -E "Logic|BSRAM|CLS" build/sipeed_tang_primer_20k/gateware/impl/pnr/project.rpt.txt
dtc -I dtb -O dts images/rv32.dtb 2>/dev/null | grep -A 10 "mac@"

```

---

## 6. Buildroot による Linux・BusyBox `httpd`・Overlay の再ビルド

### 事象：プリビルド `rootfs.cpio` に `httpd`（および `nc`）が存在しない

* **原因**: Issue #164 配布のプリビルドイメージには Web サーバ系アプレットが含まれていない。また VexRiscv-SMP は `rv32ima` / `ilp32` 構成のため、汎用 RISC-V バイナリを単体持ち込みすると `Illegal instruction` 等で動作しない。
* **解決方法**: Gateware ビルド時に自動生成される `build/sipeed_tang_primer_20k/buildroot_defconfig` をベースに、Buildroot で BusyBox `httpd` と自動起動用 Overlay を組み込んで `rootfs.cpio` を再生成する。

### 6.1 Overlay の作成（`S99httpd`・`default.script`・`index.html`）

実機検証で判明した 2 つの事象（**① `/usr/sbin/httpd` のシンボリックリンクが作られず `not found` になる**、**② `/usr/share/udhcpc/default.script` 不在のため `udhcpc` がリース取得しても IP・ルートが設定されず `Network is unreachable` になる**）を根本解決した構成を Overlay に配置する。

```bash
mkdir -p ~/fpga/rootfs_overlay/usr/share/udhcpc \
         ~/fpga/rootfs_overlay/www \
         ~/fpga/rootfs_overlay/etc/init.d

cat << 'EOF' > ~/fpga/rootfs_overlay/usr/share/udhcpc/default.script
#!/bin/sh
[ -z "$1" ] && exit 1
case "$1" in
  deconfig)
    ip addr flush dev "$interface"
    ip link set "$interface" up
    ;;
  bound|renew)
    ip addr flush dev "$interface"
    ip addr add "$ip/${mask:-24}" dev "$interface"
    if [ -n "$router" ]; then
      ip route del default 2>/dev/null || true
      for r in $router; do
        ip route add default via "$r" dev "$interface"
        break
      done
    fi
    if [ -n "$dns" ]; then
      : > /etc/resolv.conf
      for d in $dns; do
        echo "nameserver $d" >> /etc/resolv.conf
      done
    fi
    ;;
esac
EOF

cat << 'EOF' > ~/fpga/rootfs_overlay/www/index.html
<!DOCTYPE html>
<html>
<head><meta charset="utf-8"><title>Tang Primer 20K</title></head>
<body>
  <h1>Tang Primer 20K RISC-V Linux</h1>
  <p>Served by LiteX + VexRiscv-SMP + BusyBox httpd</p>
</body>
</html>
EOF

cat << 'EOF' > ~/fpga/rootfs_overlay/etc/init.d/S99httpd
#!/bin/sh
case "$1" in
  start)
    echo "Starting network (udhcpc) and httpd..."
    ip link set eth0 up
    udhcpc -i eth0 -s /usr/share/udhcpc/default.script -b
    busybox httpd -p 80 -h /www
    ;;
  stop)
    killall httpd udhcpc 2>/dev/null
    ;;
esac
EOF

chmod +x ~/fpga/rootfs_overlay/usr/share/udhcpc/default.script \
         ~/fpga/rootfs_overlay/etc/init.d/S99httpd

```

### 6.2 Buildroot のビルドと 2 つの環境依存エラー対策

* **事象 1（WSL2 `PATH` スペースエラー）**: Windows 側パス（`/mnt/c/Program Files/...`）が含まれると Buildroot が停止する → Linux 標準パスのみに絞る。
* **事象 2（Ubuntu 26.04 の `uutils` `install` エラー）**: Rust 製 `uutils` の `install` に既知不具合があり Buildroot の依存チェックで停止する → GNU coreutils 版 `gnuinstall` へ切り替える。

```bash
# 依存パッケージ導入と GNU install への切替
sudo apt update && sudo apt install -y \
  sed make binutils build-essential gcc g++ bash patch gzip bzip2 perl tar cpio unzip rsync file bc findutils libncurses-dev
sudo update-alternatives --install /usr/bin/install install /usr/bin/gnuinstall 100
install --version   # "install (GNU coreutils)" を確認

# Buildroot 取得と設定読み込み
cd ~/fpga
git clone --depth 1 https://github.com/buildroot/buildroot.git
cd buildroot

export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
make BR2_EXTERNAL=../linux-on-litex-vexriscv/buildroot/ \
     BR2_DEFCONFIG=../linux-on-litex-vexriscv/build/sipeed_tang_primer_20k/buildroot_defconfig \
     defconfig

echo "BR2_ROOTFS_OVERLAY=\"$HOME/fpga/rootfs_overlay\"" >> .config
make olddefconfig

# BusyBox で httpd を有効化
make busybox-menuconfig
# → Networking Utilities → [*] httpd を選択 → Save → Exit

# ビルド実行（初回 15〜30 分、2 回目以降は差分ビルドで数秒〜数十秒）
make -j$(nproc)

```

### 6.3 生成物の確認（シンボリックリンクの注意点）

Windows エクスプローラ経由だと `output/images/` 内のシンボリックリンクが 1 KB に見えるため、WSL2 上で `-L` を付けて実体サイズとアーカイブ内ファイルを必ず確認する。

```bash
ls -laLh ~/fpga/buildroot/output/images/
cpio -t < ~/fpga/buildroot/output/images/rootfs.cpio | grep -E "httpd|index\.html|default\.script"

```

---

## 7. microSD 配置・書き込み・実機動作確認

### 7.1 microSD カード（FAT32）直下の配置ファイル

| 配置ファイル名 | コピー元 | 備考 |
| --- | --- | --- |
| `Image` | `~/fpga/buildroot/output/images/Image` | Linux カーネル（約 8.5 MB） |
| `rootfs.cpio` | `~/fpga/buildroot/output/images/rootfs.cpio` | rootfs（約 11 MB） |
| `opensbi.bin` | `~/fpga/buildroot/output/images/fw_jump.bin` | **`opensbi.bin` にリネーム**（既存動作済み 53 KB 版の流用も可） |
| `rv32.dtb` | `~/fpga/linux-on-litex-vexriscv/images/rv32.dtb` | Ethernet ノード入り DTB |
| `boot.json` | 以下を作成 | **記述順序厳守** |

* **`boot.json` の順序制約**: LiteX の `sdcardboot` は JSON の**最終エントリをエントリポイントとして実行**するため、`opensbi.bin` を必ず末尾に記述する。

```json
{
    "Image":       "0x40000000",
    "rv32.dtb":    "0x40ef0000",
    "rootfs.cpio": "0x41000000",
    "opensbi.bin": "0x40f00000"
}

```

### 7.2 シリアル接続とビットストリーム書き込み

* **Tera Term 設定**: Interface 1 側の COM ポート、スピード **`115200 bps`**（8N1, フロー制御なし）。
* **ペースト文字落ち対策**: LiteX UART の受信バッファが小さくペースト時に文字欠落が発生するため、メニュー **「設定」→「シリアルポート」→ 送信遅延（msec/字）を `1`〜`2`** に設定する。


* **FPGA 書き込み（MSYS2 UCRT64）**:

```bash
openFPGALoader -b tangprimer20k //wsl.localhost/Ubuntu/home/ubuntu/fpga/linux-on-litex-vexriscv/build/sipeed_tang_primer_20k/gateware/sipeed_tang_primer_20k.fs

```

### 7.3 検証コマンド（BIOS / Linux）

* **DDR3 メモリテスト（BIOS コンソール有効時のみ）**:
※`bios_console = "disable"` 構成ではプロンプトを飛ばして自動ブートする。DDR3 単体検証が必要な場合のみ `bios_console = "lite"` ビルドで実行する。
```text
mem_list
mem_test 0x40000000 0x100000

```


* **Linux 側 起動確認・手動フォールバック**:
```bash
# 自動起動確認（root ログイン、パスワードなし）
ip addr show eth0
ps | grep httpd

# 手動で IP・ゲートウェイ・httpd を立ち上げる場合（/24 を必ず付与）
ip addr flush dev eth0
ip addr add 192.168.10.26/24 dev eth0
ip route add default via 192.168.10.1
ping -c 3 192.168.10.1
mkdir -p /www
echo "<h1>Tang Primer 20K RISC-V Linux</h1>" > /www/index.html
busybox httpd -p 80 -h /www

```


Windows 側ブラウザから `http://<eth0のIPアドレス>/` へアクセスし、HTML が返却されることで全工程の疎通確認が完了する。

---

## 補足：GitHub へ収集・Push する前の最終確認

現在の WSL2 環境では history #145 時点の `~/fpga/rootfs_overlay/` に `default.script` が未作成かつ `S99httpd` が `/usr/sbin/httpd` のまま残っている可能性が高いため、GitHub へ収集する前に **上記 6.1 のコマンドで Overlay を最新化 → `make -j$(nproc)` で差分ビルド** を一度通してから、前回の収集スクリプト（`patches/`・`overlay/`・`config/`・`sdcard/`・`VERSIONS.txt`）を実行すると、別環境でそのまま一発再現できる状態になります。