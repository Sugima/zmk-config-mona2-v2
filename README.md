## DYA Studio

右手側をセントラルとして、DYA Studio のキーマップ編集に対応しています。右手用ファームウェアには Studio と USB 通信用 snippet が有効です。参照元の DYA Studio 対応版に合わせ、Studio のロックと Bluetooth の接続枠も設定しています。

1. GitHub Actions でビルドした `mona2_r` と `mona2_l` のファームウェアを、それぞれ右手と左手に書き込みます。
2. 右手を USB 接続し、Chrome または Edge で [DYA Studio](https://studio.dya.cormoran.works/) を開いて USB 接続します。
3. ESC キーに割り当てられた MISC レイヤーを開き、左手の上段左から2番目（通常の W キー）を押して Studio のロックを解除します。
4. キー配置を編集して保存します。保存された設定はキーボード側に残ります。

既存の保存済みキーマップがある場合、ファームウェア更新後も新しい解除キーが反映されないことがあります。その場合は設定をバックアップしたうえで `settings_reset` を使用し、両側に通常のファームウェアを書き直してください。Bluetooth の接続枠を変更しているため、必要に応じてホスト側のペアリングを削除して再接続してください。

トラックボールの移動量・方向とスクロール量、エンコーダーの回転動作、ランタイムマクロ、ランタイムコンボ、Bluetooth 接続、スリープ設定を DYA Studio から調整できるようモジュールを追加しています。設定を永続化するには Studio で保存してください。

既存のファイル定義マクロとコンボは従来どおり動作しますが、ランタイム編集の対象とは別です。DYA Studio で新たに作成したマクロは、割り当てられた番号の `&rmacro` をキーに設定して使います。コンボも既存のものと重複しない位置で作成してください。

トラックボールの既存の自動マウスレイヤーとジェスチャー、レイヤー6のスクロール切り替えを維持しています。Studio の mouse プロセッサーは通常のポインター移動、scroll プロセッサーはレイヤー6のスクロール量を調整します。スクロール開始レイヤー、自動マウスレイヤーとジェスチャーはファームウェア側で設定します。PMW3610 の CPI や省電力設定は引き続き `mona2_r.conf` で設定します。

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
