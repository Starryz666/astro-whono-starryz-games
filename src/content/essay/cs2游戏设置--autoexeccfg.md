---
{
  title: CS2游戏设置,
  date: 2026-12-28,
  tags: [ CS2, 游戏设置 ],
  draft: false,
  archive: true,
  slug: essay-261228-2j6d
}
---

## Autoexec.cfg

```autoexec
//Shubiao
sensitivity 1.5;

//Chiqiang
viewmodel_fov 64;
viewmodel_offset_x 2;
viewmodel_offset_y 1.5;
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
bind "p" "say .unpause";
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
echo Config Loaded!
```

## expression.cfg

```expression
bind "\" "say ╭∩╮( ͡⚆ ͜ʖ ͡⚆)╭∩╮"
bind "[" "say  (╭☞ ͡° ͜ʖ ͡° )╭☞ gotcha"
bind "]" "say ╭∩╮( ° ͜ʖ͡°)╭∩╮"
```