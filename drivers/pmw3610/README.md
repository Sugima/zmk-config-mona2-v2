このドライバーは kumamuk-git/zmk-pmw3610-driver の
`5e04553ab803d24405bd45621a41310ea3050e59` を元にしています。
Zephyr 4.1 標準ドライバーの devicetree binding との重複を避けるため、
compatible と DT_DRV_COMPAT を `pixart,mona2-pmw3610` に変更しています。
既存の CPI、軸方向、省電力設定は config/mona2_r.conf で管理します。
