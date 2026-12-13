## DYA Studio

右手側をセントラルとして、DYA Studio のキーマップ編集に対応しています。右手用ファームウェアには Studio と USB 通信用 snippet が有効です。参照元の DYA Studio 対応版に合わせ、Studio のロックと Bluetooth の接続枠も設定しています。

1. GitHub Actions でビルドした `mona2_r` と `mona2_l` のファームウェアを、それぞれ右手と左手に書き込みます。
2. 右手を USB 接続し、Chrome または Edge で [DYA Studio](https://studio.dya.cormoran.works/) を開いて USB 接続します。
3. ESC キーに割り当てられた MISC レイヤーを開き、左手の上段左から2番目（通常の W キー）を押して Studio のロックを解除します。
4. キー配置を編集して保存します。保存された設定はキーボード側に残ります。

既存の保存済みキーマップがある場合、ファームウェア更新後も新しい解除キーが反映されないことがあります。その場合は設定をバックアップしたうえで `settings_reset` を使用し、両側に通常のファームウェアを書き直してください。Bluetooth の接続枠を変更しているため、必要に応じてホスト側のペアリングを削除して再接続してください。

現在対応しているのは ZMK Studio 互換のキー配置編集です。DYA Studio 固有のトラックボール調整、マクロ・コンボ編集などには追加モジュールが必要です。トラックボールの既存設定やジェスチャーはそのままです。

## COROPIT

COROPITを使用する方は以下のようにコードを編集してください。

mona2_r.overlay

修正前
```
  trackball_central: trackball_central@0 {
        status = "okay";
        compatible = "pixart,pmw3610";  //トラボセンサ用のドライバとバインド
        reg = <0>;
        spi-max-frequency = <2000000>;
        irq-gpios = <&gpio0 2 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>; //P0.02を指定(MOTION)
        cpi = <600>;
        //swap-xy;
        //invert-x; //COROPIT版ではコメントアウトを外す
        //invert-y; //COROPIT版ではコメントアウトを外す
        evt-type = <INPUT_EV_REL>;
        x-input-code = <INPUT_REL_X>;
        y-input-code = <INPUT_REL_Y>;
    };
};

```
**修正後**
```
  trackball_central: trackball_central@0 {
        status = "okay";
        compatible = "pixart,pmw3610";  //トラボセンサ用のドライバとバインド
        reg = <0>;
        spi-max-frequency = <2000000>;
        irq-gpios = <&gpio0 2 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>; //P0.02を指定(MOTION)
        cpi = <600>;
        //swap-xy;
        invert-x; //COROPIT版ではコメントアウトを外す
        invert-y; //COROPIT版ではコメントアウトを外す
        evt-type = <INPUT_EV_REL>;
        x-input-code = <INPUT_REL_X>;
        y-input-code = <INPUT_REL_Y>;
    };
};

```
