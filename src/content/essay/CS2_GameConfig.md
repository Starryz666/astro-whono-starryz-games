---
{
  title: CS2游戏设置,
  date: 2026-12-28,
  tags: [ CS2, 游戏设置 ],
  draft: false,
  archive: true,
  slug: essay-261228-95rc
}
---


## autoexec.cfg

```autoexec
//Shubiao
sensitivity 1.5;

//Chiqiang
viewmodel_fov 68;
viewmodel_offset_x 2.5;
viewmodel_offset_y 0;
viewmodel_offset_z -1.5;
viewmodel_presetpos 3;

//Leida
cl_radar_always_centered "0"
cl_radar_scale "0.25"
cl_hud_radar_scale "1"
cl_teammate_colors_show "2"

//Zhunxing
cl_crosshair_drawoutline 0;
cl_crosshairalpha 255;
cl_crosshaircolor_a 255;
cl_crosshaircolor_b 255;
cl_crosshaircolor_g 255;
cl_crosshaircolor_r 0;
cl_crosshairdot 0;
cl_crosshair_gap 1;
cl_crosshairsize 1;
cl_crosshairstyle 4;
cl_crosshairthickness 1;
cl_crosshair_sniper_width "0"
cl_crosshair_recoil "0"

//Bangding
unbindall;
bind "MOUSE_X" "yaw"
bind "MOUSE_Y" "pitch"
bind "1" "slot1";
bind "2" "slot2";
bind "3" "slot3";
bind "4" "slot6";
bind "5" "slot5";
bind "a" "+left";
bind "b" "buymenu";
bind "c" "slot8";
bind "d" "+right";
bind "e" "+use";
bind "f" "+lookatweapon";
bind "g" "drop";
bind "h" "clutch_mode_toggle";
bind "m" "teammenu";
bind "o" "say_team .drop";
bind "p" "say_team .unpause";
bind "q" "lastinv";
bind "r" "+reload";
bind "s" "+back";
bind "t" "+spray_menu";
bind "u" "messagemode2";
bind "v" "slot10";
bind "w" "+forward";
bind "x" "slot3;slot7";
bind "y" "messagemode";
bind "z" "+voicerecord";
bind "ESCAPE" "cancelselect";
bind "`" "toggleconsole";
bind "TAB" "+showscores";
bind "CAPSLOCK" "toggle cl_radar_scale 0.35 1";
bind "SHIFT" "+sprint";
bind "CTRL" "+duck";
bind "ALT" "+jump";
bind "SPACE" "+back";
bind "MOUSE1" "+attack";
bind "MOUSE2" "+attack2";
bind "MOUSE3" "player_ping";
bind "MOUSE4" "invnext";
bind "MOUSE5" "invprev";
bind "MWHEELDOWN" "+jump";
bind "MWHEELUP" "+jump";

//Qita
fps_max 400;
cl_use_opens_buy_menu "1";
gameinstructor_enable "0";
cl_autohelp "1";
mm_dedicated_search_maxping "150";
r_drawtracers_firstperson 0;
exec expression;
echo Config Loaded!;
```

准星代码：CStvzWDkP6JGpCGpkJoq4voGQxQMNjHcwjZH9or8BuUuja



## expression.cfg

```expression
bind "\" "say ╭∩╮( ͡⚆ ͜ʖ ͡⚆)╭∩╮"
bind "[" "say  (╭☞ ͡° ͜ʖ ͡° )╭☞ gotcha"
bind "]" "say ╭∩╮( ° ͜ʖ͡°)╭∩╮"
```



## 旧的持枪视角

```持枪视角
viewmodel_fov 64;
viewmodel_offset_x 2;
viewmodel_offset_y 1.5;
viewmodel_offset_z -1.5;
viewmodel_presetpos 3;
```



## 视频设置

| 选项     | 值       |
| -------- | -------- |
| 显示模式 | 全屏     |
| 纵横比   | 标准4：3 |
| 分辨率   | 1280*960 |
| 刷新率   | 最高的   |



## 高级视频选项

| 选项                  | 值               |
| --------------------- | ---------------- |
| 增强角色对比度        | 启用             |
|                       |                  |
| V-Sync                | 禁用             |
| Nvidia G-Sync         | 启用             |
| Nvidia Reflex 低延迟  | 启用             |
| 游戏最高Fps           | 400              |
| 菜单最高Fps           | 150              |
|                       |                  |
| 多重采样抗锯齿        | 4X MSAA          |
| 全局阴影效果          | 低               |
| 动态阴影              | 仅限日光         |
| 模型、贴图细节        | 高               |
| 贴图过滤模式          | 双线性           |
| 光影细节              | 低               |
| 粒子细节              | 低               |
| 环境光遮蔽            | 禁用             |
| 视差遮蔽映射          | 禁用             |
| 高动态范围            | 品质             |
| Fidelity FX超级分辨率 | 禁用（最高品质） |



## 启动项

```launch code
-exec autoexec.cfg -high -novid -allow_third_party_software -freq 160 -worldwide
```

