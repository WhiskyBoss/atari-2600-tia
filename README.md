# Atari 2600 TIA 模擬 Atari 2600 TIA

無畫面緩衝、逐 color clock 與電子束競速（racing the beam）的 TIA 模擬，單一 `index.html`、零外部相依。

- NTSC 時序：262 線/幀、228 color clocks/線（68 HBLANK + 160 可見）、76 CPU cycles/線、WSYNC。
- Playfield（PF0/PF1/PF2 位元映射、反射/重複、計分模式、優先權）、玩家（NUSIZ 份數/寬度、REFP 鏡像、VDEL）、飛彈、球、HMOVE 微調、碰撞鎖存與 CXCLR。
- 示範 kernel 在掃描線中途寫暫存器：彩虹背景、非對稱 playfield、迷宮、彈跳精靈、計分板、自由實驗（含 GRP0 圖形編輯器）。
- `window.__app` 暴露 `TIA`、`renderFrame`、`colorToRGB`、`KERNELS` 等核心邏輯供測試。

免責聲明：非營利教育用途之模擬教學工具，與 Atari 無關；NTSC 調色盤為近似值，HMOVE 梳子消隱與音訊通道為簡化模型。
