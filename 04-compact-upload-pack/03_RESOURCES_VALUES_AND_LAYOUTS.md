# UI Screens, Colors & Resources (670 total layouts, UI-first order)

> ملاحظة: الشاشات (`activity_*` ثم `fragment_*` ثم `dialog_*`) موضوعة في **أعلى الملف** مع فك رموز `@string/` و`@color/` مباشرة داخل السطور لتظهر للذكاء الاصطناعي فوراً.

## res/values/colors.xml (Design Tokens)
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <color name="GreyWhite">#FFF7F7F7</color>
  <color name="abc_decor_view_status_guard">#FF000000</color>
  <color name="abc_decor_view_status_guard_light">#FFFFFFFF</color>
  <color name="abc_search_url_text_normal">#FF7FA87F</color>
  <color name="action_bar_black_title_1f1f1f">#FF1F1F1F</color>
  <color name="action_bar_black_title_color">#FF252525</color>
  <color name="androidx_core_ripple_material_light">#1F000000</color>
  <color name="androidx_core_secondary_text_default_material_light">#8A000000</color>
  <color name="appColor">#FFFED700</color>
  <color name="app_bg">#FFF0F0F0</color>
  <color name="back_font">#FF051B28</color>
  <color name="black">#FF000000</color>
  <color name="black_transparent_0">#00000000</color>
  <color name="black_transparent_10">#1A000000</color>
  <color name="black_transparent_14">#24000000</color>
  <color name="black_transparent_15">#26000000</color>
  <color name="black_transparent_20">#33000000</color>
  <color name="black_transparent_30">#4D000000</color>
  <color name="black_transparent_40">#66000000</color>
  <color name="black_transparent_50">#80000000</color>
  <color name="black_transparent_60">#99000000</color>
  <color name="black_transparent_80">#CD000000</color>
  <color name="black_transparent_90">#E6000000</color>
  <color name="bright_foreground_disabled_material_dark">#80FFFFFF</color>
  <color name="bright_foreground_disabled_material_light">#80000000</color>
  <color name="browser_actions_bg_grey">#FFF5F5F5</color>
  <color name="browser_actions_divider_color">#1E000000</color>
  <color name="browser_actions_text_color">#DE000000</color>
  <color name="browser_actions_title_color">#FF646464</color>
  <color name="button_material_dark">#FF5A595B</color>
  <color name="button_material_light">#FFD6D7D7</color>
  <color name="cardview_dark_background">#FF424242</color>
  <color name="cardview_light_background">#FFFFFFFF</color>
  <color name="cardview_shadow_end_color">#03000000</color>
  <color name="cardview_shadow_start_color">#37000000</color>
  <color name="colorAccent">#FF000000</color>
  <color name="colorPrimaryDark">#FFFAFAFA</color>
  <color name="color_05FFF6">#FF05FFF6</color>
  <color name="color_1A1A1A">#FF1A1A1A</color>
  <color name="color_1A555555">#1A555555</color>
  <color name="color_1afa5e70">#1AFA5E70</color>
  <color name="color_222222">#FF222222</color>
  <color name="color_252525">#FF252525</color>
  <color name="color_2f0d78">#FF2F0D78</color>
  <color name="color_333333">#FF333333</color>
  <color name="color_33FFFFFF">#33FFFFFF</color>
  <color name="color_340070">#FF340070</color>
  <color name="color_383950">#FF383950</color>
  <color name="color_41FE88">#FF41FE88</color>
  <color name="color_4FFFFFFF">#4FFFFFFF</color>
  <color name="color_666666">#FF666666</color>
  <color name="color_66BCC0C3">#66BCC0C3</color>
  <color name="color_7c7d7f">#FF7C7D7F</color>
  <color name="color_80555555">#80555555</color>
  <color name="color_80FFFFFF">#80FFFFFF</color>
  <color name="color_8332CC">#FF8332CC</color>
  <color name="color_843804">#FF843804</color>
  <color name="color_974107">#FF974107</color>
  <color name="color_999999">#FF999999</color>
  <color name="color_99FFFFFF">#99FFFFFF</color>
  <color name="color_A8A8A8">#FFA8A8A8</color>
  <color name="color_CC333333">#CC333333</color>
  <color name="color_CCCCCC">#FFCCCCCC</color>
  <color name="color_D8281F">#FFD8281F</color>
  <color name="color_EEEEEE">#FFEEEEEE</color>
  <color name="color_F57495">#FFF57495</color>
  <color name="color_F6F6F6">#FFF6F6F6</color>
  <color name="color_FA5B72">#FFFA5B72</color>
  <color name="color_FA5D70">#FFFA5D70</color>
  <color name="color_FEC018">#FFFEC018</color>
  <color name="color_FF008305">#FF008305</color>
  <color name="color_FF0386FC">#FF0386FC</color>
  <color name="color_FF261A1A">#FF261A1A</color>
  <color name="color_FF2FD4EF">#FF2FD4EF</color>
  <color name="color_FF333333">#FF333333</color>
  <color name="color_FF4079FF">#FF4079FF</color>
  <color name="color_FF412403">#FF412403</color>
  <color name="color_FF44CEFF">#FF44CEFF</color>
  <color name="color_FF463BA9">#FF463BA9</color>
  <color name="color_FF495C">#FFFF495C</color>
  <color name="color_FF495C_20">#33FF495C</color>
  <color name="color_FF510C8F">#FF510C8F</color>
  <color name="color_FF518AFA">#FF518AFA</color>
  <color name="color_FF551DA7">#FF551DA7</color>
  <color name="color_FF666666">#FF666666</color>
  <color name="color_FF6862FF">#FF6862FF</color>
  <color name="color_FF71998C">#FF71998C</color>
  <color name="color_FF75470E">#FF75470E</color>
  <color name="color_FF89219F">#FF89219F</color>
  <color name="color_FF973FFC">#FF973FFC</color>
  <color name="color_FF998A71">#FF998A71</color>
  <color name="color_FF9A6F30">#FF9A6F30</color>
  <color name="color_FFA16C2F">#FFA16C2F</color>
  <color name="color_FFA437C8">#FFA437C8</color>
  <color name="color_FFA55800">#FFA55800</color>
  <color name="color_FFA8A8">#FFFFA8A8</color>
  <color name="color_FFB34500">#FFB34500</color>
  <color name="color_FFB8BACC">#FFB8BACC</color>
  <color name="color_FFB90946">#FFB90946</color>
  <color name="color_FFB96A1B">#FFB96A1B</color>
  <color name="color_FFBC7F30">#FFBC7F30</color>
  <color name="color_FFC261">#FFFFC261</color>
  <color name="color_FFC5BCCC">#FFC5BCCC</color>
  <color name="color_FFC69D78">#FFC69D78</color>
  <color name="color_FFC89D66">#FFC89D66</color>
  <color name="color_FFC90D">#FFFFC90D</color>
  <color name="color_FFCAA168">#FFCAA168</color>
  <color name="color_FFCBA068">#FFCBA068</color>
  <color name="color_FFCCCCCC">#FFCCCCCC</color>
  <color name="color_FFD1A070">#FFD1A070</color>
  <color name="color_FFD3B6">#FFFFD3B6</color>
  <color name="color_FFD5A471">#FFD5A471</color>
  <color name="color_FFE6CC9F">#FFE6CC9F</color>
  <color name="color_FFE99A29">#FFE99A29</color>
  <color name="color_FFECB267">#FFECB267</color>
  <color name="color_FFF0D124">#FFF0D124</color>
  <color name="color_FFF39F">#FFFFF39F</color>
  <color name="color_FFF5BF52">#FFF5BF52</color>
  <color name="color_FFF9B721">#FFF9B721</color>
  <color name="color_FFF9F8F4">#FFF9F8F4</color>
  <color name="color_FFF9F9F9">#FFF9F9F9</color>
  <color name="color_FFFAFAFA">#FFFAFAFA</color>
  <color name="color_FFFC9003">#FFFC9003</color>
  <color name="color_FFFCE054">#FFFCE054</color>
  <color name="color_FFFDE055">#FFFDE055</color>
  <color name="color_FFFF3D3D">#FFFF3D3D</color>
  <color name="color_FFFF4545">#FFFF4545</color>
  <color name="color_FFFF47E3">#FFFF47E3</color>
  <color name="color_FFFF9854">#FFFF9854</color>
  <color name="color_FFFFAE2D">#FFFFAE2D</color>
  <color name="color_FFFFBC0F">#FFFFBC0F</color>
  <color name="color_FFFFC839">#FFFFC839</color>
  <color name="color_FFFFC876">#FFFFC876</color>
  <color name="color_FFFFCA00">#FFFFCA00</color>
  <color name="color_FFFFCF5E">#FFFFCF5E</color>
  <color name="color_FFFFD054">#FFFFD054</color>
  <color name="color_FFFFD39A">#FFFFD39A</color>
  <color name="color_FFFFD486">#FFFFD486</color>
  <color name="color_FFFFEED1">#FFFFEED1</color>
  <color name="color_FFFFF3DD">#FFFFF3DD</color>
  <color name="color_FFFFF600">#FFFFF600</color>
  <color name="color_activity_blue_bg">#F7389FFF</color>
  <color name="color_b160f6">#FFB160F6</color>
  <color name="color_b3b3b3">#FFB3B3B3</color>
  <color name="color_background">#FFECF1F5</color>
  <color name="color_black_333333">#FF333333</color>
  <color name="color_black_b3000000">#B3000000</color>
  <color name="color_black_ff333333">#FF333333</color>
  <color name="color_black_ff666666">#FF666666</color>
  <color name="color_black_ff999999">#FF999999</color>
  <color name="color_blue_0888ff">#FF0888FF</color>
  <color name="color_bt_text">#FFB96A1B</color>
  <color name="color_c0c1c8">#FFC0C1C8</color>
  <color name="color_check_switch">#FFD1A070</color>
  <color name="color_e5e5e5">#FFE5E5E5</color>
  <color name="color_eb6715">#FFEB6715</color>
  <color name="color_f5f5f5">#FFF5F5F5</color>
  <color name="color_f7f7f7">#FFF7F7F7</color>
  <color name="color_f8f8f8">#FFF8F8F8</color>
  <color name="color_ff0e00b5">#FF0E00B5</color>
  <color name="color_ff2D3A47">#FF2D3A47</color>
  <color name="color_ff2b2c40">#FF2B2C40</color>
  <color name="color_ff2e2e2e">#FF2E2E2E</color>
  <color name="color_ff32cf8f">#FF32CF8F</color>
  <color name="color_ff3492ff">#FF3492FF</color>
  <color name="color_ff383950">#FF383950</color>
  <color name="color_ff3a3a3a">#FF3A3A3A</color>
  <color name="color_ff555555">#FF555555</color>
  <color name="color_ff565656">#FF565656</color>
  <color name="color_ff595957">#FF595957</color>
  <color name="color_ff717171">#FF717171</color>
  <color name="color_ff808080">#FF808080</color>
  <color name="color_ff8737ff">#FF8737FF</color>
  <color name="color_ff894fff">#FF894FFF</color>
  <color name="color_ff8c8c8c">#FF8C8C8C</color>
  <color name="color_ff920934">#FF920934</color>
  <color name="color_ff999999">#FF999999</color>
  <color name="color_ff9e9e9e">#FF9E9E9E</color>
  <color name="color_ffF15D49">#FFF15D49</color>
  <color name="color_ffF5F3F6">#FFF5F3F6</color>
  <color name="color_ffa19f9f">#FFA19F9F</color>
  <color name="color_ffa9b0b8">#FFA9B0B8</color>
  <color name="color_ffababab">#FFABABAB</color>
  <color name="color_ffabb4bc">#FFABB4BC</color>
  <color name="color_ffadadad">#FFADADAD</color>
  <color name="color_ffb0b0b0">#FFB0B0B0</color>
  <color name="color_ffb160f6">#FFB160F6</color>
  <color name="color_ffb1b1b1">#FFB1B1B1</color>
  <color name="color_ffb37d13">#FFB37D13</color>
  <color name="color_ffb87a25">#FFB87A25</color>
  <color name="color_ffc8164e">#FFBD1349</color>
  <color name="color_ffcecece">#FFCECECE</color>
  <color name="color_ffcf891b">#FFCF891B</color>
  <color name="color_ffd4d4d4">#FFD4D4D4</color>
  <color name="color_ffd6d6d6">#FFD6D6D6</color>
  <color name="color_ffd8d8d8">#FFD8D8D8</color>
  <color name="color_ffdba757">#FFEDBA6A</color>
  <color name="color_ffe1efea">#FFE1E1EA</color>
  <color name="color_ffe35249">#FFE35249</color>
  <color name="color_ffe8044c">#FFE8044C</color>
  <color name="color_ffebebeb">#FFEBEBEB</color>
  <color name="color_ffececec">#FFECECEC</color>
  <color name="color_ffeceeef">#FFECEEEF</color>
  <color name="color_ffefc225">#FFEFC225</color>
  <color name="color_fff1f1f1">#FFF1F1F1</color>
  <color name="color_fff24861">#FFF24861</color>
  <color name="color_fff2f2f2">#FFF2F2F2</color>
  <color name="color_fff52863">#FFF52863</color>
  <color name="color_fff9d78f">#FFF9D78F</color>
  <color name="color_fffa5a72">#FFFA5A72</color>
  <color name="color_fffa5e70">#FFFA5E70</color>
  <color name="color_fffb5971">#FFFB5971</color>
  <color name="color_fffc6dce">#FFFC6DCE</color>
  <color name="color_fffc7b9b">#FFFC7B9B</color>
  <color name="color_fffce190">#FFFCE190</color>
  <color name="color_fffcfcfc">#FFFCFCFC</color>
  <color name="color_fffd5d6f">#FFFD5D6F</color>
  <color name="color_fffd6c59">#FFFD6C59</color>
  <color name="color_fffdb8c0">#FFFDB8C0</color>
  <color name="color_fffde4b4">#FFFDE4B4</color>
  <color name="color_fffe525e">#FFFE525E</color>
  <color name="color_fffe5274">#FFFE5274</color>
  <color name="color_fffed700">#FFFED700</color>
  <color name="color_fffede32">#FFFEDE32</color>
  <color name="color_ffff1269">#FFFF1269</color>
  <color name="color_ffff3a5e">#FFFF3A5E</color>
  <color name="color_ffff4746">#FFFF4746</color>
  <color name="color_ffff497c">#FFFF497C</color>
  <color name="color_ffff4a72">#FFFF4A72</color>
  <color name="color_ffff4d61">#FFFF4D61</color>
  <color name="color_ffff5260">#FFFF5260</color>
  <color name="color_ffff5284">#FFFF5284</color>
  <color name="color_ffff5582">#FFFF5582</color>
  <color name="color_ffff5e54">#FFFF5E54</color>
  <color name="color_ffff67cc">#FFFC66CE</color>
  <color name="color_ffff6988">#FFFF6988</color>
  <color name="color_ffff6a8a">#FFFF6A8A</color>
  <color name="color_ffff6d51">#FFFF6D51</color>
  <color name="color_ffff7153">#FFFF7153</color>
  <color name="color_ffff7252">#FFFF7252</color>
  <color name="color_ffff7674">#FFFF7674</color>
  <color name="color_ffff7a7a">#FFFF7A7A</color>
  <color name="color_ffff7e73">#FFFF7E73</color>
  <color name="color_ffff8337">#FFFF8337</color>
  <color name="color_ffff8e63">#FFFF8E63</color>
  <color name="color_ffff9fab">#FFFF9FAB</color>
  <color name="color_ffffc824">#FFFFC824</color>
  <color name="color_ffffc86c">#FFFFC86C</color>
  <color name="color_ffffcb71">#FFFFCB71</color>
  <color name="color_ffffd07e">#FFFFD07E</color>
  <color name="color_ffffe8a4">#FFFFE8A4</color>
  <color name="color_ffffe9e5">#FFFFE9E5</color>
  <color name="color_ffffed49">#FFFFED49</color>
  <color name="color_ffffee45">#FFFFEE45</color>
  <color name="color_fffff4b8">#FFFFF4B8</color>
  <color name="color_fffff7f2">#FFFFF7F2</color>
  <color name="color_gray_d9d9d9">#FFD9D9D9</color>
  <color name="color_green_00d3a9">#FF00D3A9</color>
  <color name="color_green_disable">#FFA2EFE0</color>
  <color name="color_grey_555555">#FF555555</color>
  <color name="color_grey_999999">#FF999999</color>
  <color name="color_grey_eaeaea">#FFEAEAEA</color>
  <color name="color_red_ccfa3c55">#CCFA3C55</color>
  <color name="color_split_line_cccccc">#FFCCCCCC</color>
  <color name="color_split_line_d9d9d9">#FFD9D9D9</color>
  <color name="color_theme">#FFFA5B72</color>
  <color name="color_white">#FFFFFFFF</color>
  <color name="color_yellow_796413">#FF796413</color>
  <color name="com_accountkit_default_skin_background">#FFF7F7F7</color>
  <color name="com_accountkit_whatsapp_disable_background">#FFF5F6F7</color>
  <color name="com_accountkit_whatsapp_disable_border">#FFEBEDF0</color>
  <color name="com_accountkit_whatsapp_disable_text">#FFBEC3C9</color>
  <color name="com_accountkit_whatsapp_enable_background">#FFFFFFFF</color>
  <color name="com_accountkit_whatsapp_enable_border">#FF444950</color>
  <color name="com_accountkit_whatsapp_enable_text">#FF455A64</color>
  <color name="com_accountkit_whatsapp_green">#FF25D366</color>
  <color name="com_facebook_blue">#FF1877F2</color>
  <color name="com_facebook_button_background_color_disabled">#FFEBEDF0</color>
  <color name="com_facebook_button_background_color_pressed">#FF186BDA</color>
  <color name="com_facebook_button_send_background_color_pressed">#FF006FFF</color>
  <color name="com_facebook_device_auth_text">#FF90949C</color>
  <color name="com_facebook_likeboxcountview_border_color">#FF6A7180</color>
  <color name="com_facebook_likeboxcountview_text_color">#FF6A7180</color>
  <color name="com_facebook_likeview_text_color">#FF6A7180</color>
  <color name="com_facebook_messenger_blue">#FF0084FF</color>
  <color name="com_facebook_primary_button_disabled_text_color">#FFBCC3C9</color>
  <color name="com_facebook_primary_button_pressed_text_color">#FFDADDE2</color>
  <color name="com_facebook_primary_button_text_color">#FFFFFFFF</color>
  <color name="com_smart_login_code">#FF3C6499</color>
  <color name="common_bg_color">#FFF1F1F1</color>
  <color name="common_color_11">#FFFFFFFF</color>
  <color name="common_color_14_transparent_87">#DE000000</color>
  <color name="common_color_2">#FFF7F7F7</color>
  <color name="common_color_9">#FF999999</color>
  <color name="common_divider_color">#FFF7F7F7</color>
  <color name="common_divider_color_1">#FFEEEEEE</color>
  <color name="common_google_signin_btn_text_dark_disabled">#1F000000</color>
  <color name="common_google_signin_btn_text_light_default">#90000000</color>
  <color name="common_google_signin_btn_text_light_disabled">#1F000000</color>
  <color name="common_google_signin_btn_text_light_focused">#90000000</color>
  <color name="common_google_signin_btn_text_light_pressed">#DE000000</color>
  <color name="contact_letter_idx_bg">#33000000</color>
  <color name="contact_list_hover">#FFD9D9D9</color>
  <color name="contact_search_hit">#FF02D3A9</color>
  <color name="crop__button_bar">#FFF3F3F3</color>
  <color name="crop__button_text">#FF666666</color>
  <color name="crop__selector_focused">#77000000</color>
  <color name="crop__selector_pressed">#FFAAAAAA</color>
  <color name="design_bottom_navigation_shadow_color">#14000000</color>
  <color name="design_dark_default_color_background">#FF121212</color>
  <color name="design_dark_default_color_error">#FFCF6679</color>
  <color name="design_dark_default_color_on_background">#FFFFFFFF</color>
  <color name="design_dark_default_color_on_error">#FF000000</color>
  <color name="design_dark_default_color_on_primary">#FF000000</color>
  <color name="design_dark_default_color_on_secondary">#FF000000</color>
  <color name="design_dark_default_color_on_surface">#FFFFFFFF</color>
  <color name="design_dark_default_color_primary">#FFBA86FC</color>
  <color name="design_dark_default_color_primary_dark">#FF000000</color>
  <color name="design_dark_default_color_primary_variant">#FF3700B3</color>
  <color name="design_dark_default_color_secondary">#FF03DAC6</color>
  <color name="design_dark_default_color_secondary_variant">#FF03DAC6</color>
  <color name="design_dark_default_color_surface">#FF121212</color>
  <color name="design_default_color_background">#FFFFFFFF</color>
  <color name="design_default_color_error">#FFB00020</color>
  <color name="design_default_color_on_background">#FF000000</color>
  <color name="design_default_color_on_error">#FFFFFFFF</color>
  <color name="design_default_color_on_primary">#FFFFFFFF</color>
  <color name="design_default_color_on_secondary">#FF000000</color>
  <color name="design_default_color_on_surface">#FF000000</color>
  <color name="design_default_color_primary">#FF6200EE</color>
  <color name="design_default_color_primary_dark">#FF3700B3</color>
  <color name="design_default_color_primary_variant">#FF3700B3</color>
  <color name="design_default_color_secondary">#FF03DAC6</color>
  <color name="design_default_color_secondary_variant">#FF018786</color>
  <color name="design_default_color_surface">#FFFFFFFF</color>
  <color name="design_fab_shadow_mid_color">#14000000</color>
  <color name="design_fab_shadow_start_color">#44000000</color>
  <color name="design_fab_stroke_end_inner_color">#0A000000</color>
  <color name="design_fab_stroke_end_outer_color">#0F000000</color>
  <color name="design_fab_stroke_top_inner_color">#1AFFFFFF</color>
  <color name="design_fab_stroke_top_outer_color">#2EFFFFFF</color>
  <color name="design_snackbar_background_color">#FF323232</color>
  <color name="dim_foreground_disabled_material_dark">#80BEBEBE</color>
  <color name="dim_foreground_disabled_material_light">#80323232</color>
  <color name="dim_foreground_material_dark">#FFBEBEBE</color>
  <color name="dim_foreground_material_light">#FF323232</color>
  <color name="error_color_material_dark">#FFFF7043</color>
  <color name="error_color_material_light">#FFFF5722</color>
  <color name="gray7">#FFC5C4C4</color>
  <color name="gray_fafafa">#FFFAFAFA</color>
  <color name="gray_light_2">#FFE8E8E8</color>
  <color name="grey">#FF333333</color>
  <color name="highlighted_text_material_dark">#6680CBC4</color>
  <color name="highlighted_text_material_light">#66009688</color>
  <color name="im_list_select_hover">#FFDBDBDB</color>
  <color name="item_hover">#FFDBDBDB</color>
  <color name="ksw_md_ripple_checked">#33019285</color>
  <color name="ksw_md_ripple_normal">#1E000000</color>
  <color name="ksw_md_solid_checked">#FF019285</color>
  <color name="ksw_md_solid_checked_disable">#FFAAAAAA</color>
  <color name="ksw_md_solid_disable">#FFFFFFFF</color>
  <color name="ksw_md_solid_normal">#FFECECEC</color>
  <color name="ksw_md_solid_shadow">#33000000</color>
  <color name="line_color">#FFEEEEEE</color>
  <color name="m3_ref_palette_black">#FF000000</color>
  <color name="m3_ref_palette_error0">#FF000000</color>
  <color name="m3_ref_palette_error10">#FF410E0B</color>
  <color name="m3_ref_palette_error100">#FFFFFFFF</color>
  <color name="m3_ref_palette_error20">#FF601
```

## res/layout/activity_login_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_login_main_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.international.widget.video.FixedTextureView android:id="@id/videoView" android:layout_width="-1" android:layout_height="-1">
  </com.juxiao.androidx.international.widget.video.FixedTextureView>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_12" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_contact_us" android:paddingLeft="@dimen/dp_10" android:paddingTop="@dimen/dp_7" android:paddingRight="@dimen/dp_10" android:paddingBottom="@dimen/dp_7" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_60" android:text="@string/wallet_call_us /* "Contact us" */" android:includeFontPadding="false" android:layout_marginEnd="@dimen/dp_15" android:paddingHorizontal="@dimen/dp_10" android:paddingVertical="@dimen/dp_7" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0" app:solidColor="@color/black_transparent_50 /* #80000000 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_width="@dimen/dp_197" android:layout_height="@dimen/dp_68" android:layout_marginTop="@dimen/dp_158" android:src="@mipmap/launch_login_logo_title" android:layout_centerHorizontal="true" android:contentDescription="@res/0x00000000" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <FrameLayout android:id="@id/iv_login_google" android:background="@drawable/bg_gg_login_bt" android:layout_width="0dp" android:layout_height="@dimen/dp_56" android:layout_marginBottom="@dimen/dp_24" app:layout_constraintBottom_toTopOf="@id/iv_login_facebook" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintWidth_max="@dimen/dp_290">
    <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_gravity="0x800013" android:layout_width="@dimen/dp_28" android:layout_height="@dimen/dp_28" android:layout_marginLeft="@dimen/dp_14" android:src="@mipmap/ic_login_google" android:contentDescription="@res/0x00000000">
    </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
    <TextView android:textSize="@dimen/sp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_gravity="0x11" android:layout_width="-2" android:layout_height="-2" android:text="Google">
    </TextView>
  </FrameLayout>
  <FrameLayout android:id="@id/iv_login_facebook" android:background="@drawable/bg_fb_login_bt" android:visibility="2" android:layout_width="0dp" android:layout_height="@dimen/dp_56" android:layout_marginBottom="@dimen/dp_24" app:layout_constraintBottom_toTopOf="@id/ll_or" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintWidth_max="@dimen/dp_290">
    <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_gravity="0x800013" android:layout_width="@dimen/dp_28" android:layout_height="@dimen/dp_28" android:layout_marginLeft="@dimen/dp_14" android:src="@mipmap/ic_login_face_book" android:contentDescription="@res/0x00000000">
    </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
    <TextView android:textSize="@dimen/sp_14" android:textColor="@color/white /* #FFFFFFFF */" android:layout_gravity="0x11" android:layout_width="-2" android:layout_height="-2" android:text="Facebook">
    </TextView>
  </FrameLayout>
  <LinearLayout android:gravity="0x10" android:id="@id/ll_or" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_24" app:layout_constraintBottom_toTopOf="@id/iv_login_phone" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
    <View android:background="@color/white /* #FFFFFFFF */" android:layout_width="@dimen/dp_80" android:layout_height="@dimen/dp_1">
    </View>
    <TextView android:textSize="@dimen/sp_14" android:textColor="@color/white /* #FFFFFFFF */" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_20" android:layout_marginRight="@dimen/dp_20" android:text="OR" android:layout_marginHorizontal="@dimen/dp_20">
    </TextView>
    <View android:background="@color/white /* #FFFFFFFF */" android:layout_width="@dimen/dp_80" android:layout_height="@dimen/dp_1">
    </View>
  </LinearLayout>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_gravity="0x800005" android:id="@id/iv_login_phone" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_40" android:src="@mipmap/ic_login_phone" android:contentDescription="@res/0x00000000" app:layout_constraintBottom_toTopOf="@id/tv_agreement_start" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_10" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_agreement_start" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginBottom="@dimen/dp_48" android:text="@string/agreement_start_tips /* "By signing up, you agree to our" */" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintHorizontal_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_main_splash.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_main_splash_0" android:layout_width="-1" android:layout_height="-1">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:orientation="1" android:id="@id/iv_activity" android:visibility="2" android:layout_width="-1" android:layout_height="-1" android:scaleType="6" android:contentDescription="@res/0x00000000">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <com.opensource.svgaplayer.SVGAImageView android:id="@id/svga_activity" android:visibility="2" android:layout_width="-1" android:layout_height="-1" android:scaleType="6" app:clearsAfterDetached="true" app:clearsAfterStop="true">
  </com.opensource.svgaplayer.SVGAImageView>
  <com.juxiao.androidx.widget.DrawableTextView android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x800005" android:id="@id/tv_skip" android:paddingLeft="@dimen/dp_11" android:paddingTop="@dimen/dp_7" android:paddingRight="@dimen/dp_11" android:paddingBottom="@dimen/dp_7" android:visibility="2" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_56" android:includeFontPadding="false" android:textDirection="5" android:layout_marginEnd="@dimen/dp_12" android:paddingHorizontal="@dimen/dp_11" android:paddingVertical="@dimen/dp_7" app:d_radius="@dimen/dp_6" app:drawableType="0" app:solidColor="@color/black_transparent_30 /* #4D000000 */">
  </com.juxiao.androidx.widget.DrawableTextView>
</FrameLayout>
```

## res/layout/activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:id="@id/root" android:tag="layout/activity_main_0" android:layout_width="-1" android:layout_height="-1">
  <FrameLayout android:id="@id/main_fragment" android:layout_width="-1" android:layout_height="-1" android:layout_above="@id/main_tab_layout">
  </FrameLayout>
  <com.kiyo.mobile.ui.widget.tab.TabView android:id="@id/main_tab_layout" android:paddingTop="@dimen/dp_12" android:paddingBottom="@dimen/dp_20" android:layout_width="-1" android:layout_height="@dimen/dp_70" android:layout_alignParentBottom="true">
  </com.kiyo.mobile.ui.widget.tab.TabView>
</RelativeLayout>
```

## res/layout/activity_about.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_about_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:title="@string/title_about_text /* "About KIYO" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x1" android:id="@id/img_about_logo" android:layout_width="@dimen/dp_100" android:layout_height="@dimen/dp_100" android:layout_marginTop="131dp" android:src="@mipmap/ic_launcher" android:layout_below="@id/toolbar" android:layout_centerHorizontal="true" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="#ffaeadb0" android:layout_gravity="0x1" android:id="@id/versions" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_19" android:layout_below="@id/img_about_logo" android:layout_centerHorizontal="true">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_17" android:textColor="#ff363537" android:layout_gravity="0x1" android:id="@id/about_slogan" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_13" android:text="KIYO" android:layout_below="@id/versions" android:layout_centerHorizontal="true">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="#ff363537" android:gravity="0x1" android:layout_gravity="0x51" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_20" android:layout_marginRight="@dimen/dp_20" android:layout_marginBottom="@dimen/dp_20" android:text="@string/about_company_name /* "Time Online Information Technology Co.,Ltd" */" android:layout_alignParentBottom="true" android:layout_centerHorizontal="true" android:layout_marginHorizontal="@dimen/dp_20">
  </androidx.appcompat.widget.AppCompatTextView>
</RelativeLayout>
```

## res/layout/activity_add_music_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="@dimen/dp_70">
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="3" android:gravity="0x800003" android:id="@id/music_name" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_20" android:layout_marginRight="@dimen/dp_20" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_20" app:layout_constraintBottom_toTopOf="@id/artist_name" app:layout_constraintEnd_toStartOf="@id/delete_btn" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="#4dffffff" android:ellipsize="3" android:id="@id/artist_name" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_6" android:maxWidth="@dimen/dp_150" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/music_name">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="#4dffffff" android:id="@id/tv_duration" android:layout_width="-2" android:layout_height="-2" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/artist_name" app:layout_constraintStart_toEndOf="@id/artist_name" app:layout_constraintTop_toTopOf="@id/artist_name">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/delete_btn" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/icon_delete_music" android:scaleType="5" android:layout_marginEnd="@dimen/dp_10" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <View android:background="@color/white_alpha_10 /* #1AFFFFFF */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_alignParentBottom="true" android:layout_marginStart="20dp" app:layout_constraintBottom_toBottomOf="0">
  </View>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_bill.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_bill_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:title="@string/bill_title /* "Bill" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/mi_bill_indicator" android:layout_width="-1" android:layout_height="@dimen/dp_40">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <View android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_half">
  </View>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/vp_bill" android:layout_width="-1" android:layout_height="-1">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</LinearLayout>
```

## res/layout/activity_binder_phone_number.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_binder_phone_number_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/bind_phone /* "Binding mobile number" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_phone_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_110" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_27" android:layout_height="@dimen/dp_18" android:layout_centerVertical="true" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_11" app:layout_constraintBottom_toBottomOf="@id/tv_phone_county_code" app:layout_constraintStart_toStartOf="@id/dt_phone_item" app:layout_constraintTop_toTopOf="@id/tv_phone_county_code">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_phone_county_code" android:layout_width="-2" android:layout_height="0dp" android:textDirection="5" android:paddingStart="@dimen/dp_7" android:paddingEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/iv_national_flag" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:id="@id/view_line" android:background="@color/color_ffcecece /* #FFCECECE */" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_10" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/tv_phone_county_code" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </View>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/phone_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_phone /* "Please enter phone number" */" android:maxLines="1" android:maxLength="20" android:inputType="0x3" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_4" android:autofillHints="@string/input_phone /* "Please enter phone number" */" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintEnd_toEndOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/view_line" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_verify_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_phone_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:gravity="0x10" android:id="@id/code_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/please_input_verify_code /* "Please enter code" */" android:maxLines="1" android:singleLine="true" android:maxLength="6" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x2" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_10" android:autofillHints="@string/please_input_verify_code /* "Please enter code" */" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toStartOf="@id/code_get_tv" app:layout_constraintStart_toStartOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:textColor="#ffa16c2f" android:gravity="0x11" android:id="@id/code_get_tv" android:layout_width="@dimen/dp_76" android:layout_height="@dimen/dp_32" android:minWidth="@dimen/dp_50" android:text="@string/send /* "Send" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_12" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toEndOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item" app:solidColor="#ffffefd3">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatButton android:enabled="false" android:textSize="@dimen/dp_16" android:textColor="@color/colorPrimaryDark /* #FFFAFAFA */" android:id="@id/btn_binder_request" android:background="@drawable/bg_login_next" android:layout_width="-1" android:layout_height="@dimen/dp_45" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="80dp" android:layout_marginRight="@dimen/dp_33" android:text="@string/ensure_bind /* "Confirm binding" */" android:textAllCaps="false" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_33" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatButton>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_common_web_view.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_common_web_view_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightImg="true" app:ivRightImgRes="@drawable/ic_share" app:rightImageState="0x8" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <ProgressBar android:id="@id/progress_bar" android:layout_width="-1" android:layout_height="2dp" android:max="100" android:progress="0" android:progressDrawable="@drawable/progress_drawable" style="@style/Widget.AppCompat.ProgressBar.Horizontal">
  </ProgressBar>
  <WebView android:id="@id/webview" android:layout_width="-1" android:layout_height="-1">
  </WebView>
</LinearLayout>
```

## res/layout/activity_complete_info.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_complete_info_0" android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/complete_user_info /* "complete information" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.ruffian.library.widget.REditText android:textSize="16sp" android:textColor="@color/color_333333 /* #FF333333 */" android:textColorHint="#ffcccccc" android:ellipsize="3" android:gravity="0x10" android:id="@id/ed_input" android:paddingLeft="12dp" android:paddingTop="8dp" android:paddingRight="12dp" android:paddingBottom="8dp" android:focusable="true" android:focusableInTouchMode="true" android:layout_width="-1" android:layout_height="57dp" android:layout_marginLeft="@dimen/dp_47" android:layout_marginTop="@dimen/dp_50" android:layout_marginRight="@dimen/dp_47" android:hint="@string/nick /* "Nickname" */" android:maxLines="1" android:maxLength="200" android:inputType="0x1" android:imeOptions="0x4" android:layout_marginHorizontal="@dimen/dp_47" android:paddingHorizontal="12dp" android:paddingVertical="8dp" app:background_normal="@color/color_FFFAFAFA /* #FFFAFAFA */" app:corner_radius="29dp" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </com.ruffian.library.widget.REditText>
  <com.ruffian.library.widget.RTextView android:id="@id/tv_male_bg" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_40" app:icon_normal_top="@drawable/ic_register_male" app:icon_selected_top="@drawable/ic_register_male_selected" app:layout_constraintEnd_toStartOf="@id/tv_female_bg" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/ed_input">
  </com.ruffian.library.widget.RTextView>
  <com.ruffian.library.widget.RTextView android:textSize="20sp" android:gravity="0x11" android:id="@id/tv_male" android:layout_width="-2" android:layout_height="-2" android:text="@string/gender_male /* "male" */" android:drawablePadding="@dimen/dp_6" app:icon_normal_right="@res/0x00000000" app:icon_selected_right="@drawable/ic_register_selector" app:layout_constraintEnd_toEndOf="@id/tv_male_bg" app:layout_constraintStart_toStartOf="@id/tv_male_bg" app:layout_constraintTop_toBottomOf="@id/tv_male_bg" app:text_color_normal="@color/color_FFCCCCCC /* #FFCCCCCC */" app:text_color_selected="@color/color_FF333333 /* #FF333333 */">
  </com.ruffian.library.widget.RTextView>
  <com.ruffian.library.widget.RTextView android:id="@id/tv_female_bg" android:layout_width="-2" android:layout_height="-2" app:icon_normal_top="@drawable/ic_register_female" app:icon_selected_top="@drawable/ic_register_female_selected" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/tv_male_bg" app:layout_constraintTop_toTopOf="@id/tv_male_bg">
  </com.ruffian.library.widget.RTextView>
  <com.ruffian.library.widget.RTextView android:textSize="20sp" android:gravity="0x11" android:id="@id/tv_female" android:layout_width="-2" android:layout_height="-2" android:text="@string/gender_female /* "female" */" android:drawablePadding="@dimen/dp_6" app:icon_normal_right="@res/0x00000000" app:icon_selected_right="@drawable/ic_register_selector" app:layout_constraintEnd_toEndOf="@id/tv_female_bg" app:layout_constraintStart_toStartOf="@id/tv_female_bg" app:layout_constraintTop_toBottomOf="@id/tv_female_bg" app:text_color_normal="@color/color_FFCCCCCC /* #FFCCCCCC */" app:text_color_selected="@color/color_FF333333 /* #FF333333 */">
  </com.ruffian.library.widget.RTextView>
  <com.ruffian.library.widget.RTextView android:textSize="18sp" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/dtv_confirm" android:layout_width="-1" android:layout_height="@dimen/dp_48" android:layout_marginLeft="@dimen/dp_47" android:layout_marginTop="@dimen/dp_88" android:layout_marginRight="@dimen/dp_47" android:text="@string/confirm /* "Confirm" */" android:layout_marginHorizontal="@dimen/dp_47" app:background_normal="@array/bg_complete_info" app:corner_radius="@dimen/dp_24" app:gradient_orientation="6" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_male" app:solidColor="@color/color_FF495C /* #FFFF495C */">
  </com.ruffian.library.widget.RTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_custom_room_background.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_custom_room_background_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:title="@string/custom_back_image_title /* "Customize theme" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="-1" android:fillViewport="true">
    <androidx.constraintlayout.widget.ConstraintLayout android:layout_width="-1" android:layout_height="-1">
      <View android:id="@id/view_custom_background" android:background="@drawable/shape_custom_upload_img" android:layout_width="-1" android:layout_height="@dimen/dp_230" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_30" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
      </View>
      <androidx.constraintlayout.widget.Group android:id="@id/group_upload_state" android:layout_width="-2" android:layout_height="-2" app:constraint_referenced_ids="iv_upload_state, tv_upload_state">
      </androidx.constraintlayout.widget.Group>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_upload_state" android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/ic_upload_image" app:layout_constraintBottom_toTopOf="@id/tv_upload_state" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/view_custom_background" app:layout_constraintVertical_chainStyle="2">
      </androidx.appcompat.widget.AppCompatImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/black_transparent_40 /* #66000000 */" android:gravity="0x11" android:id="@id/tv_upload_state" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_30" android:layout_marginTop="@dimen/dp_13" android:layout_marginRight="@dimen/dp_30" android:text="@string/upload_tips /* "Choose your theme" */" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_30" app:layout_constraintBottom_toBottomOf="@id/view_custom_background" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_upload_state">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_review_upload" android:visibility="2" android:layout_width="@dimen/dp_250" android:layout_height="445dp" android:layout_marginTop="@dimen/dp_30" android:scaleType="6" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
      </androidx.appcompat.widget.AppCompatImageView>
      <Space android:id="@id/space_review" android:layout_width="-2" android:layout_height="-2" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_review_upload" app:layout_goneMarginTop="@dimen/dp_260">
      </Space>
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_upload" android:layout_width="-1" android:layout_height="@dimen/dp_50" android:layout_marginLeft="@dimen/dp_25" android:layout_marginTop="@dimen/dp_22" android:layout_marginRight="@dimen/dp_25" android:layout_marginHorizontal="@dimen/dp_25" app:d_radius="@dimen/dp_25" app:drawableType="0" app:endColor="@color/color_ffff5284 /* #FFFF5284 */" app:layout_constraintTop_toBottomOf="@id/space_review" app:startColor="@color/color_ffff7e73 /* #FFFF7E73 */">
      </com.juxiao.androidx.widget.DrawableTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_14" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_upload_title" android:layout_width="-2" android:layout_height="-2" android:text="@string/upload /* "Upload" */" android:includeFontPadding="false" app:layout_constraintBottom_toTopOf="@id/tv_upload_price" app:layout_constraintEnd_toEndOf="@id/tv_upload" app:layout_constraintStart_toStartOf="@id/tv_upload" app:layout_constraintTop_toTopOf="@id/tv_upload" app:layout_constraintVertical_chainStyle="2">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_12" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_upload_price" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_5" android:includeFontPadding="false" android:drawablePadding="@dimen/dp_4" android:drawableStart="@mipmap/icon_upload_image_gold" app:layout_constraintBottom_toBottomOf="@id/tv_upload" app:layout_constraintEnd_toEndOf="@id/tv_upload" app:layout_constraintStart_toStartOf="@id/tv_upload" app:layout_constraintTop_toBottomOf="@id/tv_upload_title">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_20" android:textStyle="0x1" android:textColor="@color/color_fffb5971 /* #FFFB5971 */" android:id="@id/tv_rule_title" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_24" android:text="@string/upload_image_text /* "How to upload theme" */" android:drawablePadding="@dimen/dp_5" android:drawableStart="@mipmap/ic_title_start" android:drawableEnd="@mipmap/ic_title_end" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_upload">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_first" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_24" android:layout_marginTop="@dimen/dp_30" android:layout_marginRight="@dimen/dp_24" android:src="@mipmap/ic_upload_first" android:layout_marginHorizontal="@dimen/dp_24" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_rule_title">
      </androidx.appcompat.widget.AppCompatImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textStyle="0x1" android:textColor="@color/black /* #FF000000 */" android:gravity="0x800003" android:id="@id/tv_first" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:text="@string/upload_image_first /* "Choose Image" */" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" android:layout_toEndOf="@id/iv_first" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_first" app:layout_constraintTop_toTopOf="@id/iv_first">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/black_transparent_40 /* #66000000 */" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_7" android:text="@string/upload_image_first_tips /* "Please choose the image you wish to upload" */" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_first" app:layout_constraintTop_toBottomOf="@id/tv_first">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_second" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_24" android:layout_marginTop="@dimen/dp_30" android:layout_marginRight="@dimen/dp_24" android:src="@mipmap/upload_image_second" android:layout_marginHorizontal="@dimen/dp_24" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_first">
      </androidx.appcompat.widget.AppCompatImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textStyle="0x1" android:textColor="@color/black /* #FF000000 */" android:gravity="0x800003" android:id="@id/tv_second" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:text="@string/upload_image_second /* "Upload Image" */" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" android:layout_toEndOf="@id/iv_first" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_second" app:layout_constraintTop_toTopOf="@id/iv_second">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/black_transparent_40 /* #66000000 */" android:id="@id/tv_second_content" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_7" android:text="@string/upload_image_second_tips /* "Choose the image to upload, this operation will confirm gold coins deduction." */" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_second" app:layout_constraintTop_toBottomOf="@id/tv_second">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_third" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_24" android:layout_marginTop="@dimen/dp_30" android:layout_marginRight="@dimen/dp_24" android:src="@mipmap/icon_upload_third" android:layout_marginHorizontal="@dimen/dp_24" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_second_content">
      </androidx.appcompat.widget.AppCompatImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textStyle="0x1" android:textColor="@color/black /* #FF000000 */" android:gravity="0x800003" android:id="@id/tv_third" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:text="@string/upload_image_third /* "Review in progress" */" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_third" app:layout_constraintTop_toTopOf="@id/iv_third">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/black_transparent_40 /* #66000000 */" android:id="@id/tv_third_content" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_7" android:text="@string/upload_image_third_tips" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_third" app:layout_constraintTop_toBottomOf="@id/tv_third">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_fourth" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_24" android:layout_marginTop="@dimen/dp_30" android:layout_marginRight="@dimen/dp_24" android:src="@mipmap/icon_upload_fourth" android:layout_marginHorizontal="@dimen/dp_24" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_third_content">
      </androidx.appcompat.widget.AppCompatImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textStyle="0x1" android:textColor="@color/black /* #FF000000 */" android:gravity="0x800003" android:id="@id/tv_fourth" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:text="@string/upload_image_fourth /* "Review Status" */" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_28" android:layout_marginEnd="@dimen/dp_24" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_fourth" app:layout_constraintTop_toTopOf="@id/iv_fourth">
      </androidx.appcompat.widget.AppCompatTe
```

## res/layout/activity_debug_lazy_fragment.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_debug_lazy_fragment_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/view_pager" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:overScrollMode="2" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_debug_play_lottie.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_debug_play_lottie_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatButton android:id="@id/showGiftView" android:layout_width="@dimen/dp_100" android:layout_height="@dimen/dp_50" android:text="@string/open /* "Open" */" android:textAllCaps="false" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatButton>
  <com.airbnb.lottie.LottieAnimationView android:id="@id/lottie" android:layout_width="@dimen/dp_70" android:layout_height="@dimen/dp_70" android:layout_marginTop="@dimen/dp_70" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:lottie_autoPlay="false" app:lottie_imageAssetsFolder="images/" app:lottie_loop="true">
  </com.airbnb.lottie.LottieAnimationView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_debug_tool.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_debug_tool_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatButton android:id="@id/showGiftView" android:layout_width="@dimen/dp_100" android:layout_height="@dimen/dp_50" android:text="@string/open /* "Open" */" android:textAllCaps="false" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.appcompat.widget.AppCompatButton>
  <androidx.appcompat.widget.AppCompatButton android:id="@id/showLazyFragment" android:layout_width="@dimen/dp_100" android:layout_height="@dimen/dp_50" android:text="lazyFragment" android:textAllCaps="false" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/showGiftView">
  </androidx.appcompat.widget.AppCompatButton>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_dress_up_mall_backpack.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_dress_up_mall_backpack_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/shop_mine /* "Mine" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/mi_dress_type" android:layout_width="-1" android:layout_height="@dimen/dp_40" android:layout_marginTop="@dimen/dp_5" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/vp_shop" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:overScrollMode="2" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintTop_toBottomOf="@id/mi_dress_type">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
  <com.opensource.svgaplayer.SVGAImageView android:id="@id/svga_imageview" android:visibility="2" android:layout_width="-1" android:layout_height="-1" android:scaleType="6" app:autoPlay="true" app:clearsAfterDetached="true" app:clearsAfterStop="true" app:loopCount="1">
  </com.opensource.svgaplayer.SVGAImageView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_dress_up_mall.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_dress_up_mall_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/dress_up_mall /* "Mall" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_rules" android:padding="@dimen/dp_8" android:layout_width="@dimen/dp_40" android:layout_height="@dimen/dp_40" android:layout_marginBottom="@dimen/dp_2" android:src="@mipmap/icon_shop_rules" app:layout_constraintBottom_toBottomOf="@id/toolbar" app:layout_constraintEnd_toStartOf="@id/iv_my">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_my" android:padding="@dimen/dp_8" android:layout_width="@dimen/dp_40" android:layout_height="@dimen/dp_40" android:layout_marginBottom="@dimen/dp_2" android:src="@mipmap/icon_shop_my" android:layout_marginEnd="@dimen/dp_8" app:layout_constraintBottom_toBottomOf="@id/toolbar" app:layout_constraintEnd_toEndOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.kiyo.mobile.ui.widget.WearPreviewView android:id="@id/hw_iv" android:layout_width="@dimen/dp_80" android:layout_height="@dimen/dp_80" android:layout_marginTop="@dimen/dp_5" android:layout_centerInParent="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </com.kiyo.mobile.ui.widget.WearPreviewView>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/mi_dress_type" android:layout_width="-1" android:layout_height="@dimen/dp_40" android:layout_marginTop="@dimen/dp_5" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/hw_iv">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/vp_shop" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:overScrollMode="2" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintTop_toBottomOf="@id/mi_dress_type">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
  <com.opensource.svgaplayer.SVGAImageView android:id="@id/svga_imageview" android:visibility="2" android:layout_width="-1" android:layout_height="-1" android:scaleType="6" app:autoPlay="true" app:clearsAfterDetached="true" app:clearsAfterStop="true" app:loopCount="1">
  </com.opensource.svgaplayer.SVGAImageView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_fans_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_fans_list_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/my_fan /* "My fans" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="-1" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/common_id_swipe_refresh_layout" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/common_id_recycler_view" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</LinearLayout>
```

## res/layout/activity_feedback.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_feedback_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:rightTitleSize="@dimen/dp_16" app:title="@string/setting_feedback /* "Feedback" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="18sp" android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:padding="16dp" android:layout_width="-2" android:layout_height="-2" android:text="@string/feedback_content /* "Feedback content" */" android:textDirection="5">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/text_size_14" android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800003" android:id="@id/edt_content" android:background="#fff1f1f1" android:padding="@dimen/dp_15" android:layout_width="-1" android:layout_height="140dp" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:hint="@string/feedback_content_desc /* "Please describe your problem and situation in detail, thank you for your valuable comments.." */" android:inputType="0x20001" android:textDirection="5" android:autofillHints="@string/feedback_content_desc /* "Please describe your problem and situation in detail, thank you for your valuable comments.." */">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatButton android:textSize="@dimen/text_size_15" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/btn_commit" android:background="@drawable/shape_fa5b72_bg" android:layout_width="-1" android:layout_height="@dimen/dp_40" android:layout_marginLeft="15dp" android:layout_marginTop="@dimen/dp_50" android:layout_marginRight="15dp" android:text="@string/submit /* "Submit" */" android:textAllCaps="false" android:textDirection="5" android:layout_marginHorizontal="15dp" style="?attr/0x0101032b">
  </androidx.appcompat.widget.AppCompatButton>
</LinearLayout>
```

## res/layout/activity_forget_psw.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_forget_psw_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" android:layout_width="-1" android:layout_height="-2" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/forget_password /* "Forget password" */" app:titleColor="@color/color_383950 /* #FF383950 */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_phone_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_110" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_27" android:layout_height="@dimen/dp_18" android:layout_centerVertical="true" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_11" app:layout_constraintBottom_toBottomOf="@id/tv_phone_county_code" app:layout_constraintStart_toStartOf="@id/dt_phone_item" app:layout_constraintTop_toTopOf="@id/tv_phone_county_code">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_phone_county_code" android:layout_width="-2" android:layout_height="0dp" android:textDirection="5" android:paddingStart="@dimen/dp_7" android:paddingEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/iv_national_flag" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:id="@id/view_line" android:background="@color/color_ffcecece /* #FFCECECE */" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_10" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/tv_phone_county_code" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </View>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/phone_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_phone /* "Please enter phone number" */" android:maxLines="1" android:maxLength="20" android:inputType="0x3" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_4" android:autofillHints="@string/input_phone /* "Please enter phone number" */" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintEnd_toEndOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/view_line" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_verify_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_phone_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/code_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/please_input_verify_code /* "Please enter code" */" android:maxLines="1" android:singleLine="true" android:maxLength="6" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x2" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_10" android:autofillHints="@string/please_input_verify_code /* "Please enter code" */" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toStartOf="@id/code_get_tv" app:layout_constraintStart_toStartOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:textColor="#ffa16c2f" android:gravity="0x11" android:id="@id/code_get_tv" android:layout_width="@dimen/dp_76" android:layout_height="@dimen/dp_32" android:minWidth="@dimen/dp_50" android:text="@string/send /* "Send" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_12" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toEndOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item" app:solidColor="#ffffefd3">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/et_password" android:background="@drawable/shape_login_r_30_white" android:paddingLeft="@dimen/dp_20" android:paddingRight="@dimen/dp_20" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:hint="@string/please_input_new_pwd /* "Please input new password" */" android:maxLines="1" android:maxLength="12" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x81" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginHorizontal="@dimen/dp_33" android:paddingHorizontal="@dimen/dp_20" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/et_password_again" android:background="@drawable/shape_login_r_30_white" android:paddingLeft="@dimen/dp_20" android:paddingRight="@dimen/dp_20" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:hint="@string/confirm_password /* "Enter your password again" */" android:maxLines="1" android:maxLength="12" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x81" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginHorizontal="@dimen/dp_33" android:paddingHorizontal="@dimen/dp_20" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/et_password">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatTextView android:enabled="false" android:textSize="@dimen/dp_18" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/btn_modify" android:background="@drawable/bg_login_next" android:layout_width="0dp" android:layout_height="@dimen/dp_48" android:layout_marginLeft="@dimen/dp_57" android:layout_marginRight="@dimen/dp_57" android:layout_marginBottom="@dimen/dp_175" android:text="@string/reset_password /* "Reset Password" */" android:layout_marginHorizontal="@dimen/dp_57" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintWidth_max="@dimen/dp_260">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_gift_good_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:id="@id/container" android:layout_width="-1" android:layout_height="@dimen/dp_80">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_gravity="0x800013" android:id="@id/imageView" android:layout_width="@dimen/dp_50" android:layout_height="@dimen/dp_50" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_15">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:gravity="0x800003" android:layout_gravity="0x800013" android:id="@id/tv_item_name" android:layout_width="-2" android:layout_height="-2" android:maxWidth="@dimen/dp_150" android:maxLines="1" android:textDirection="5" android:layout_marginStart="@dimen/dp_80">
  </androidx.appcompat.widget.AppCompatTextView>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:layout_gravity="0x800015" android:id="@id/bu_invite" android:paddingLeft="@dimen/dp_18" android:paddingTop="@dimen/dp_4" android:paddingRight="@dimen/dp_18" android:paddingBottom="@dimen/dp_4" android:layout_width="-2" android:layout_height="-2" android:text="@string/gift_send_text /* "Send" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_15" android:paddingHorizontal="@dimen/dp_18" android:paddingVertical="@dimen/dp_4" app:d_radius="@dimen/dp_15" app:drawableType="0" app:solidColor="@color/mm_theme /* #FFD1A070 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <View android:layout_gravity="0x50" android:id="@id/top_line" android:background="#fff5f5f5" android:layout_width="-1" android:layout_height="1px" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
  </View>
</FrameLayout>
```

## res/layout/activity_gift_wall_state_edit_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:gravity="0x11" android:orientation="1" android:paddingLeft="@dimen/dp_12" android:paddingRight="@dimen/dp_12" android:paddingBottom="@dimen/dp_14" android:layout_width="-1" android:layout_height="-2" android:animateLayoutChanges="true" android:paddingHorizontal="@dimen/dp_12">
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/item_pic_iv" android:layout_width="@dimen/dp_52" android:layout_height="@dimen/dp_52" android:layout_marginTop="@dimen/dp_5" android:scaleType="7" android:layout_centerHorizontal="true" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_hide_background" android:visibility="2" android:layout_width="@dimen/dp_64" android:layout_height="@dimen/dp_64" android:layout_centerHorizontal="true" app:d_radius="@dimen/dp_6" app:drawableType="0" app:solidColor="@color/black_transparent_10 /* #1A000000 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_lock" android:visibility="2" android:layout_width="@dimen/dp_14" android:layout_height="@dimen/dp_14" android:layout_marginTop="@dimen/dp_25" android:src="@mipmap/ic_gift_wall_item_lock" android:layout_centerHorizontal="true">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_9" android:textStyle="0x1" android:textColor="@color/selector_gift_wall_edit_gift_name" android:ellipsize="3" android:gravity="0x11" android:id="@id/gift_name_tv" android:layout_width="-1" android:layout_height="-2" android:layout_marginTop="@dimen/dp_70" android:lines="1" android:includeFontPadding="false" android:textDirection="5">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatCheckBox android:id="@id/ck_hide_state" android:background="@res/0x00000000" android:padding="@dimen/dp_0" android:clickable="false" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="-11dp" android:button="@drawable/selector_gift_wall_edit_check" android:layout_alignBottom="@id/item_pic_iv" android:layout_marginEnd="-7dp" android:layout_alignEnd="@id/item_pic_iv">
  </androidx.appcompat.widget.AppCompatCheckBox>
</RelativeLayout>
```

## res/layout/activity_gift_wall_state_eidt.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_gift_wall_state_eidt_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightTitle="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:rightTitle="@string/save /* "Save" */" app:rightTitleColor="@color/color_bt_text /* #FFB96A1B */" app:rightTitleSize="@dimen/dp_18" app:title="@string/receive_gifts /* "Gift received" */" app:titleColor="@color/color_333333 /* #FF333333 */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_gift_wall_tips" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_12" android:text="@string/gift_wall_edit_tips /* "You can choose to hide gifts that are only visible to you and not to other users." */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintEnd_toStartOf="@id/ck_all_state" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatCheckBox android:textSize="@dimen/dp_14" android:textColor="#ffffc71f" android:id="@id/ck_all_state" android:background="@res/0x00000000" android:layout_width="-2" android:layout_height="@dimen/dp_24" android:button="@drawable/selector_gift_wall_edit_check" android:text="@string/gift_wall_edit_all_hide /* "All hide" */" android:includeFontPadding="false" android:textDirection="5" android:paddingStart="@dimen/dp_5" android:paddingEnd="@dimen/dp_0" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/tv_gift_wall_tips" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/tv_gift_wall_tips">
  </androidx.appcompat.widget.AppCompatCheckBox>
  <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_marginTop="@dimen/dp_24" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_gift_wall_tips">
    <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2" app:layoutManager="androidx.recyclerview.widget.GridLayoutManager" app:spanCount="4">
    </androidx.recyclerview.widget.RecyclerView>
  </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_give_goods.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_give_goods_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:title="@string/send_to_ta /* "Send" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/give_goods_indicator" android:layout_width="-1" android:layout_height="@dimen/dp_45">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/vp_give_goods" android:layout_width="-1" android:layout_height="-1">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</LinearLayout>
```

## res/layout/activity_invitation_division.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/bonus_title /* "My share reward" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_invite_bg" android:layout_width="-1" android:layout_height="-2" android:src="@mipmap/divide_into_gold_bg" android:scaleType="1" android:contentDescription="@res/0x00000000" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_today_title" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="0dp" android:layout_height="-2" android:text="@string/today_bonus_j /* "Today's share (gold coin)" */" android:lines="1" android:paddingHorizontal="@dimen/dp_15" app:layout_constraintBottom_toTopOf="@id/bonus_num" app:layout_constraintEnd_toStartOf="@id/tv_cumulative_title" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toStartOf="@id/iv_invite_bg" app:layout_constraintTop_toTopOf="@id/iv_invite_bg" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:layout_gravity="0x1" android:id="@id/bonus_num" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:text="0" app:layout_constraintBottom_toBottomOf="@id/iv_invite_bg" app:layout_constraintEnd_toEndOf="@id/tv_today_title" app:layout_constraintStart_toStartOf="@id/tv_today_title" app:layout_constraintTop_toBottomOf="@id/tv_today_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="3" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/tv_cumulative_title" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="0dp" android:layout_height="-2" android:text="@string/today_bonus_j_t /* "Cumulative total share (gold coin)" */" android:lines="1" android:paddingHorizontal="@dimen/dp_15" app:layout_constraintBottom_toTopOf="@id/bonus_num_total" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toEndOf="@id/tv_today_title" app:layout_constraintTop_toTopOf="@id/iv_invite_bg" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:layout_gravity="0x1" android:id="@id/bonus_num_total" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:text="0" app:layout_constraintBottom_toBottomOf="@id/iv_invite_bg" app:layout_constraintEnd_toEndOf="@id/tv_cumulative_title" app:layout_constraintStart_toStartOf="@id/tv_cumulative_title" app:layout_constraintTop_toBottomOf="@id/tv_cumulative_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textStyle="0x1" android:textColor="@color/color_666666 /* #FF666666 */" android:gravity="0x10" android:id="@id/tv_time" android:background="@color/color_ffF5F3F6 /* #FFF5F3F6 */" android:paddingLeft="@dimen/dp_18" android:paddingRight="@dimen/dp_18" android:layout_width="-1" android:layout_height="@dimen/dp_35" android:text="@string/bonus_info /* "Divide into details" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_18" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_invite_bg">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_time" android:padding="@dimen/dp_5" android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/divide_into_calendar" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/tv_time" app:layout_constraintEnd_toEndOf="@id/tv_time" app:layout_constraintTop_toTopOf="@id/tv_time">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_time">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:scrollbars="0x200" android:layout_width="-1" android:layout_height="-1">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_invitation_people.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/invitation_title /* "Invitation details" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_invite_bg" android:layout_width="-1" android:layout_height="-2" android:src="@mipmap/divide_into_arrow_bg" android:scaleType="1" android:contentDescription="@res/0x00000000" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.appcompat.widget.AppCompatImageView>
  <TextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_today_title" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="0dp" android:layout_height="-2" android:text="@string/today_invitation_p /* "Number of invitations today" */" android:lines="1" android:textDirection="5" android:paddingHorizontal="@dimen/dp_15" app:layout_constraintBottom_toTopOf="@id/invite_num" app:layout_constraintEnd_toStartOf="@id/tv_cumulative_title" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toStartOf="@id/iv_invite_bg" app:layout_constraintTop_toTopOf="@id/iv_invite_bg" app:layout_constraintVertical_chainStyle="2">
  </TextView>
  <TextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:layout_gravity="0x1" android:id="@id/invite_num" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:text="0" android:textDirection="5" app:layout_constraintBottom_toBottomOf="@id/iv_invite_bg" app:layout_constraintEnd_toEndOf="@id/tv_today_title" app:layout_constraintStart_toStartOf="@id/tv_today_title" app:layout_constraintTop_toBottomOf="@id/tv_today_title">
  </TextView>
  <TextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="3" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/tv_cumulative_title" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="0dp" android:layout_height="-2" android:text="@string/total_invitation_p /* "Cumulative number of invitations" */" android:lines="1" android:textDirection="5" android:paddingHorizontal="@dimen/dp_15" app:layout_constraintBottom_toTopOf="@id/invite_num_total" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toEndOf="@id/tv_today_title" app:layout_constraintTop_toTopOf="@id/iv_invite_bg" app:layout_constraintVertical_chainStyle="2">
  </TextView>
  <TextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:layout_gravity="0x1" android:id="@id/invite_num_total" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:text="0" android:textDirection="5" app:layout_constraintBottom_toBottomOf="@id/iv_invite_bg" app:layout_constraintEnd_toEndOf="@id/tv_cumulative_title" app:layout_constraintStart_toStartOf="@id/tv_cumulative_title" app:layout_constraintTop_toBottomOf="@id/tv_cumulative_title">
  </TextView>
  <TextView android:textSize="@dimen/text_size_13" android:textColor="@color/color_666666 /* #FF666666 */" android:gravity="0x11" android:layout_gravity="0x10" android:id="@id/tv_invite_list" android:background="@color/color_ffF5F3F6 /* #FFF5F3F6 */" android:layout_width="0dp" android:layout_height="@dimen/dp_35" android:text="@string/invitation_fr_list /* "Invitation list" */" android:textDirection="5" app:layout_constraintEnd_toStartOf="@id/tv_invite_time" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_invite_bg">
  </TextView>
  <TextView android:textSize="@dimen/text_size_13" android:textColor="@color/color_666666 /* #FF666666 */" android:gravity="0x800015" android:layout_gravity="0x10" android:id="@id/tv_invite_time" android:background="@color/color_ffF5F3F6 /* #FFF5F3F6 */" android:layout_width="0dp" android:layout_height="@dimen/dp_35" android:text="@string/reg_time /* "Registration time" */" android:textDirection="5" android:paddingStart="@dimen/dp_0" android:paddingEnd="@dimen/dp_18" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toEndOf="@id/tv_invite_list" app:layout_constraintTop_toBottomOf="@id/iv_invite_bg">
  </TextView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintBottom_toTopOf="@id/view_divider" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_invite_list">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:scrollbars="0x200" android:layout_width="-1" android:layout_height="-1">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
  <View android:id="@id/view_divider" android:background="@color/color_66BCC0C3 /* #66BCC0C3 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginBottom="@dimen/dp_8" app:layout_constraintBottom_toTopOf="@id/invitation_fr" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </View>
  <com.juxiao.androidx.widget.DrawableTextView android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/invitation_fr" android:layout_width="-1" android:layout_height="@dimen/dp_45" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_8" android:layout_marginRight="@dimen/dp_15" android:layout_marginBottom="@dimen/dp_8" android:text="@string/invitation_more /* "Invite more friends" */" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_15" android:layout_marginVertical="@dimen/dp_8" app:d_radius="@dimen/dp_24" app:drawableType="0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:solidColor="#ff08ce9e">
  </com.juxiao.androidx.widget.DrawableTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_layout_base_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightImg="true" app:hasRightTitle="true" app:rightImageState="0x8" app:rightTextState="0x8" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <include layout="@layout/layout_base_mvp_list">
  </include>
</LinearLayout>
```

## res/layout/activity_layout_select_country.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasLine="false" app:hasRightImg="false" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:lineColor="@color/transparent /* #00000000 */" app:rightImageState="0x8" app:title="@string/please_select_country /* "Choose country or region" */" app:titleColor="@color/color_333333 /* #FF333333 */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.legacy.widget.Space android:id="@id/sp_input" android:layout_width="-1" android:layout_height="@dimen/dp_56" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.legacy.widget.Space>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dtv_bg" android:layout_width="0dp" android:layout_height="@dimen/dp_32" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintBottom_toBottomOf="@id/sp_input" app:layout_constraintEnd_toStartOf="@id/bt_search" app:layout_constraintStart_toStartOf="@id/sp_input" app:layout_constraintTop_toTopOf="@id/sp_input" app:solidColor="@color/color_fff2f2f2 /* #FFF2F2F2 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_search" android:layout_width="@dimen/dp_16" android:layout_height="@dimen/dp_16" android:src="@mipmap/icon_home_search" android:tint="@color/color_CCCCCC /* #FFCCCCCC */" android:layout_marginStart="@dimen/dp_9" app:layout_constraintBottom_toBottomOf="@id/dtv_bg" app:layout_constraintStart_toStartOf="@id/dtv_bg" app:layout_constraintTop_toTopOf="@id/dtv_bg" app:tint="@color/color_CCCCCC /* #FFCCCCCC */">
  </androidx.appcompat.widget.AppCompatImageView>
  <EditText android:textSize="@dimen/dp_16" android:id="@id/et_search" android:background="@color/transparent /* #00000000 */" android:layout_width="0dp" android:layout_height="0dp" android:hint="@string/search_country /* "Search country" */" android:lines="1" android:imeOptions="0x3" android:layout_marginStart="@dimen/dp_9" app:layout_constraintBottom_toBottomOf="@id/dtv_bg" app:layout_constraintEnd_toEndOf="@id/dtv_bg" app:layout_constraintStart_toEndOf="@id/iv_search" app:layout_constraintTop_toTopOf="@id/dtv_bg">
  </EditText>
  <TextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/bt_search" android:padding="@dimen/dp_8" android:layout_width="-2" android:layout_height="-2" android:text="@string/search /* "Search" */" android:layout_marginStart="@dimen/dp_4" app:layout_constraintBottom_toBottomOf="@id/sp_input" app:layout_constraintEnd_toEndOf="@id/sp_input" app:layout_constraintStart_toEndOf="@id/dtv_bg" app:layout_constraintTop_toTopOf="@id/sp_input">
  </TextView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:orientation="1" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_weight="1" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintTop_toBottomOf="@id/sp_input">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_local_music_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="@dimen/dp_70">
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="3" android:gravity="0x800003" android:id="@id/music_name" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_80" app:layout_constraintBottom_toTopOf="@id/artist_name" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="#4dffffff" android:ellipsize="3" android:id="@id/artist_name" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_6" android:maxWidth="@dimen/dp_150" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/music_name">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_13" android:textColor="#4dffffff" android:id="@id/tv_duration" android:layout_width="-2" android:layout_height="-2" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/artist_name" app:layout_constraintStart_toEndOf="@id/artist_name" app:layout_constraintTop_toTopOf="@id/artist_name">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/add_btn" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/icon_add_music" android:scaleType="5" android:layout_marginEnd="@dimen/dp_10" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/ok_btn" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/icon_ok_music" android:scaleType="5" android:layout_marginEnd="@dimen/dp_10" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <View android:background="#1affffff" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0">
  </View>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_lucky_bag_record_list_item_header.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-2">
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_lucky_bag_record_bg" android:layout_width="-1" android:layout_height="0dp" android:src="@mipmap/ic_lucky_bag_record_item_header_bg" android:scaleType="1" android:contentDescription="@res/0x00000000" app:layout_constraintDimensionRatio="375:103" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.legacy.widget.Space android:id="@id/space" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_1" app:layout_constraintBottom_toBottomOf="@id/iv_lucky_bag_record_bg" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.legacy.widget.Space>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_avatar" android:layout_width="@dimen/dp_92" android:layout_height="@dimen/dp_92" android:contentDescription="@res/0x00000000" app:layout_constraintBottom_toBottomOf="@id/space" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/space">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_20" android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:gravity="0x800005" android:id="@id/tv_nick" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_16" android:maxLines="1" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintEnd_toStartOf="@id/tv_nick_suf" app:layout_constraintHorizontal_chainStyle="2" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_avatar" app:layout_constraintWidth_max="-2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_20" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_nick_suf" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_16" android:text="@string/send_lucky_bag /* "Send Lucky Bag" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_15" app:layout_constraintBaseline_toBaselineOf="@id/tv_nick" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/tv_nick">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/tv_receive_count" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_56" android:layout_marginStart="@dimen/dp_15" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_nick">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/tv_total_count" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_56" android:layout_marginEnd="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toBottomOf="@id/tv_nick">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_12" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_receive_count">
  </View>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_lucky_bag_record_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="62dp">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_avatar" android:layout_width="@dimen/dp_44" android:layout_height="@dimen/dp_44" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_22" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textStyle="0x1" android:textColor="@color/title_ff212121 /* #FF212121 */" android:ellipsize="3" android:id="@id/tv_nick" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_3" android:maxLines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_24" android:layout_marginEnd="@dimen/dp_8" app:layout_constraintEnd_toStartOf="@id/iv_gold" app:layout_constraintStart_toEndOf="@id/iv_avatar" app:layout_constraintTop_toTopOf="@id/iv_avatar">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_666666 /* #FF666666 */" android:id="@id/tv_time" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_3" android:textDirection="5" android:layout_marginStart="@dimen/dp_24" app:layout_constraintBottom_toBottomOf="@id/iv_avatar" app:layout_constraintStart_toEndOf="@id/iv_avatar">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_gold" android:layout_width="@dimen/dp_22" android:layout_height="@dimen/dp_22" android:src="@mipmap/ic_charge_item_gold" android:layout_marginEnd="@dimen/dp_8" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toStartOf="@id/tv_gold" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x11" android:id="@id/tv_gold" android:layout_width="-2" android:layout_height="-2" android:textDirection="5" android:layout_marginEnd="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="0dp" android:layout_height="@dimen/dp_1" android:layout_marginStart="@dimen/dp_24" android:layout_marginEnd="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/iv_avatar">
  </View>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_medal_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_medal_list_0" android:background="@mipmap/bg_medal" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasRightImg="true" app:ivRightImgRes="@mipmap/ic_medal_rule" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:leftImgRes="@drawable/arrow_left_white" app:title="@string/me_menu_medal /* "My Badge" */" app:titleColor="@color/white /* #FFFFFFFF */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.constraintlayout.widget.Group android:id="@id/group_wear" android:visibility="2" android:layout_width="-2" android:layout_height="-2" app:constraint_referenced_ids="medal_wear_view, tv_wear">
  </androidx.constraintlayout.widget.Group>
  <com.kiyo.mobile.ui.me.user.widget.MedalWearView android:id="@id/medal_wear_view" android:layout_width="0dp" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_16" android:layout_marginTop="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </com.kiyo.mobile.ui.me.user.widget.MedalWearView>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_20" android:textColor="@color/color_FF261A1A /* #FF261A1A */" android:gravity="0x11" android:id="@id/tv_wear" android:layout_width="@dimen/dp_206" android:layout_height="@dimen/dp_42" android:layout_marginTop="@dimen/dp_18" android:text="@string/up_medal /* "Wear badge" */" android:textDirection="5" app:d_radius="@dimen/dp_21" app:drawableType="0" app:endColor="@color/color_FFC89D66 /* #FFC89D66 */" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/medal_wear_view" app:startColor="@color/color_FFE6CC9F /* #FFE6CC9F */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_background" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_marginLeft="@dimen/dp_12" android:layout_marginTop="@dimen/dp_37" android:layout_marginRight="@dimen/dp_12" android:layout_marginBottom="@dimen/dp_12" android:layout_marginHorizontal="@dimen/dp_12" app:d_radius="@dimen/dp_12" app:drawableType="0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_wear" app:layout_goneMarginTop="@dimen/dp_12" app:leftTopRadius="@dimen/dp_16" app:rightTopRadius="@dimen/dp_16" app:solidColor="@color/transparent /* #00000000 */" app:strikeColor="#45c7c7c7" app:strikeWidth="@dimen/dp_1">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/tab_indicator" android:layout_width="0dp" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_12" android:layout_marginTop="@dimen/dp_16" android:layout_marginRight="@dimen/dp_12" android:layout_marginHorizontal="@dimen/dp_12" app:layout_constraintEnd_toEndOf="@id/dt_background" app:layout_constraintStart_toStartOf="@id/dt_background" app:layout_constraintTop_toTopOf="@id/dt_background">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/viewPager" android:layout_width="0dp" android:layout_height="0dp" android:layout_marginLeft="@dimen/dp_12" android:layout_marginRight="@dimen/dp_12" android:layout_marginBottom="@dimen/dp_12" android:layout_marginHorizontal="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_background" app:layout_constraintEnd_toEndOf="@id/dt_background" app:layout_constraintStart_toStartOf="@id/dt_background" app:layout_constraintTop_toBottomOf="@id/tab_indicator">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_message_setting.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_message_setting_0" android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightTitle="true" app:rightTitle="@string/save /* "Save" */" app:rightTitleColor="@color/color_bt_text /* #FFB96A1B */" app:rightTitleSize="@dimen/dp_18" app:title="@string/user_message_setting /* "Message settings" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <TextView android:textSize="@dimen/dp_14" android:textColor="@color/color_CCCCCC /* #FFCCCCCC */" android:background="@color/color_fffcfcfc /* #FFFCFCFC */" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_10" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_10" android:layout_width="-1" android:layout_height="-2" android:text="@string/message_setting_tip /* "Accept private messsages from" */" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_10">
  </TextView>
  <LinearLayout android:gravity="0x10" android:id="@id/ll_all" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_21" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_21" android:layout_width="-1" android:layout_height="-2" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_21">
    <TextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/message_setting_all /* "All users" */" android:layout_weight="1">
    </TextView>
    <ImageView android:id="@id/iv_all" android:layout_width="@dimen/dp_18" android:layout_height="@dimen/dp_18" android:src="@drawable/ic_message_set_unselect">
    </ImageView>
  </LinearLayout>
  <View android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
  </View>
  <LinearLayout android:gravity="0x10" android:id="@id/ll_friend" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_21" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_21" android:layout_width="-1" android:layout_height="-2" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_21">
    <TextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/message_setting_friends /* "Friends" */" android:layout_weight="1">
    </TextView>
    <ImageView android:id="@id/iv_friend" android:layout_width="@dimen/dp_18" android:layout_height="@dimen/dp_18" android:src="@drawable/ic_message_set_unselect">
    </ImageView>
  </LinearLayout>
  <View android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
  </View>
  <LinearLayout android:gravity="0x10" android:id="@id/ll_follow" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_21" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_21" android:layout_width="-1" android:layout_height="-2" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_21">
    <TextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/message_setting_follow /* "Followed users" */" android:layout_weight="1">
    </TextView>
    <ImageView android:id="@id/iv_follow" android:layout_width="@dimen/dp_18" android:layout_height="@dimen/dp_18" android:src="@drawable/ic_message_set_unselect">
    </ImageView>
  </LinearLayout>
  <View android:background="@color/color_fffcfcfc /* #FFFCFCFC */" android:layout_width="-1" android:layout_height="-2" android:layout_weight="1">
  </View>
</LinearLayout>
```

## res/layout/activity_modify_info.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:id="@id/layout_coordinator" android:tag="layout/activity_modify_info_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:hasRightTitle="true" app:rightTitle="@string/save /* "Save" */" app:rightTitleColor="@color/color_999999 /* #FF999999 */" app:rightTitleSize="@dimen/text_size_16" app:title="@string/app_name /* "Kiyo" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.cardview.widget.CardView android:layout_width="-1" android:layout_height="-2" android:layout_margin="8dp" app:cardCornerRadius="8dp" app:cardElevation="3dp">
    <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/text_size_14" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x800003" android:id="@id/et_content" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_20" android:paddingTop="@dimen/dp_10" android:paddingRight="@dimen/dp_20" android:paddingBottom="@dimen/dp_10" android:layout_width="-1" android:layout_height="@dimen/dp_100" android:maxLength="200" android:textDirection="5" android:textAlignment="5" android:paddingHorizontal="@dimen/dp_20" android:paddingVertical="@dimen/dp_10">
    </androidx.appcompat.widget.AppCompatEditText>
    <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x800013" android:id="@id/et_content_nick" android:background="@color/white /* #FFFFFFFF */" android:visibility="2" android:layout_width="-1" android:layout_height="@dimen/dp_45" android:singleLine="true" android:textDirection="5" android:textAlignment="5" android:paddingStart="@dimen/dp_20" android:paddingEnd="@dimen/dp_0">
    </androidx.appcompat.widget.AppCompatEditText>
  </androidx.cardview.widget.CardView>
  <View android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_1">
  </View>
</LinearLayout>
```

## res/layout/activity_music_player_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-1">
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/image_bg" android:layout_width="-1" android:layout_height="-1" android:src="@mipmap/bg_room_audio_default" android:scaleType="6" android:layout_alignParentTop="true" android:contentDescription="@res/0x00000000" android:layout_alignParentStart="true">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasLine="true" app:hasRightImg="true" app:ivRightImgRes="@drawable/ic_add_music" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:leftImgRes="@drawable/arrow_left_white" app:lineColor="@color/white_alpha_10 /* #1AFFFFFF */" app:rightImageState="0x0" app:title="@string/my_music_play /* "My player" */" app:titleColor="@color/white /* #FFFFFFFF */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:orientation="1" android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintBottom_toTopOf="@id/tv_controller" app:layout_constraintTop_toBottomOf="@id/toolbar">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_controller" android:layout_width="-1" android:layout_height="@dimen/dp_60" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x10" android:id="@id/iv_music_play_pause_btn" android:layout_width="@dimen/dp_50" android:layout_height="@dimen/dp_50" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:tint="@color/white /* #FFFFFFFF */" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/tv_controller" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/tv_controller">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="3" android:id="@id/tv_song_name" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintBottom_toTopOf="@id/tv_artist_name" app:layout_constraintEnd_toStartOf="@id/iv_music_adjust_voice" app:layout_constraintStart_toEndOf="@id/iv_music_play_pause_btn" app:layout_constraintTop_toTopOf="@id/tv_controller" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="#4dffffff" android:ellipsize="3" android:id="@id/tv_artist_name" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_5" android:layout_marginRight="@dimen/dp_15" android:lines="1" android:includeFontPadding="false" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/tv_controller" app:layout_constraintEnd_toStartOf="@id/iv_music_adjust_voice" app:layout_constraintStart_toEndOf="@id/iv_music_play_pause_btn" app:layout_constraintTop_toBottomOf="@id/tv_song_name">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_music_adjust_voice" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/icon_adjust_voice" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/tv_controller" app:layout_constraintEnd_toEndOf="@id/tv_controller" app:layout_constraintTop_toTopOf="@id/tv_controller">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.kiyo.mobile.room.audio.widget.VoiceSeekView android:id="@id/music_seek_view" android:visibility="2" android:layout_width="-1" android:layout_height="-1">
  </com.kiyo.mobile.room.audio.widget.VoiceSeekView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_my_wallet_layout_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="@dimen/dp_168" android:elevation="0dp" app:cardCornerRadius="@dimen/dp_12" app:cardElevation="0dp">
  <androidx.constraintlayout.widget.ConstraintLayout android:background="@color/color_white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="-1">
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_discount" android:background="@mipmap/ic_charge_discount" android:visibility="2" android:layout_width="@dimen/dp_74" android:layout_height="@dimen/dp_20" android:text="Discount" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
    </androidx.appcompat.widget.AppCompatTextView>
    <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_hot" android:visibility="2" android:layout_width="@dimen/dp_22" android:layout_height="@dimen/dp_28" android:layout_margin="@dimen/dp_12" android:src="@mipmap/ic_charge_hot" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
    </androidx.appcompat.widget.AppCompatImageView>
    <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_coin" android:layout_width="@dimen/dp_60" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_19" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
    </androidx.appcompat.widget.AppCompatImageView>
    <TextView android:textSize="@dimen/dp_26" android:textStyle="0x1" android:textColor="@color/color_FFB96A1B /* #FFB96A1B */" android:gravity="0x11" android:layout_gravity="0x10" android:id="@id/tv_diamond_count" android:layout_width="-2" android:layout_height="-2" android:lines="1" android:includeFontPadding="false" android:textDirection="5" app:layout_constraintBottom_toTopOf="@id/tv_special_notice" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_goneMarginBottom="@dimen/dp_10">
    </TextView>
    <TextView android:textColor="@color/color_ff565656 /* #FF565656 */" android:id="@id/tv_special_notice" android:visibility="2" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_10" android:includeFontPadding="false" android:layout_centerVertical="true" android:textDirection="5" app:layout_constraintBottom_toTopOf="@id/tv_cost_count" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
    </TextView>
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_FFC69D78 /* #FFC69D78 */" android:gravity="0x11" android:id="@id/tv_cost_count" android:background="@color/color_FFFFF3DD /* #FFFFF3DD */" android:layout_width="-1" android:layout_height="@dimen/dp_36" android:textDirection="5" app:layout_constraintBottom_toBottomOf="0">
    </androidx.appcompat.widget.AppCompatTextView>
  </androidx.constraintlayout.widget.ConstraintLayout>
</androidx.cardview.widget.CardView>
```

## res/layout/activity_pwd_login.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_pwd_login_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" android:layout_width="-1" android:layout_height="-2" app:hasRightTitle="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/password_login /* "Password login" */" app:titleColor="@color/color_383950 /* #FF383950 */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_phone_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_110" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_27" android:layout_height="@dimen/dp_18" android:layout_centerVertical="true" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_11" app:layout_constraintBottom_toBottomOf="@id/tv_phone_county_code" app:layout_constraintStart_toStartOf="@id/dt_phone_item" app:layout_constraintTop_toTopOf="@id/tv_phone_county_code">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_phone_county_code" android:layout_width="-2" android:layout_height="0dp" android:textDirection="5" android:paddingStart="@dimen/dp_7" android:paddingEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/iv_national_flag" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:id="@id/view_line" android:background="@color/color_ffcecece /* #FFCECECE */" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_10" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/tv_phone_county_code" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </View>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/phone_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_phone /* "Please enter phone number" */" android:maxLines="1" android:maxLength="20" android:inputType="0x3" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_4" android:autofillHints="@string/input_phone /* "Please enter phone number" */" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintEnd_toEndOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/view_line" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/pwd_edt" android:background="@drawable/shape_login_r_30_white" android:paddingLeft="@dimen/dp_20" android:paddingRight="@dimen/dp_20" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:hint="@string/input_password /* "Please enter password" */" android:maxLines="1" android:maxLength="12" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x81" android:textAlignment="5" android:layout_marginHorizontal="@dimen/dp_33" android:paddingHorizontal="@dimen/dp_20" android:autofillHints="@string/input_password /* "Please enter password" */" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x11" android:id="@id/tv_register" android:layout_width="-2" android:layout_height="@dimen/dp_30" android:layout_marginTop="12dp" android:text="SMS Login" android:layout_marginStart="@dimen/dp_4" app:layout_constraintStart_toStartOf="@id/pwd_edt" app:layout_constraintTop_toBottomOf="@id/pwd_edt">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x11" android:id="@id/contact_us_tv" android:layout_width="-2" android:layout_height="@dimen/dp_30" android:layout_marginTop="12dp" android:text="@string/wallet_call_us /* "Contact us" */" app:layout_constraintEnd_toEndOf="@id/pwd_edt" app:layout_constraintTop_toBottomOf="@id/pwd_edt">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:id="@id/line" android:background="@color/color_333333 /* #FF333333 */" android:layout_width="0.5dp" android:layout_height="@dimen/dp_8" android:alpha="0.5" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/contact_us_tv" app:layout_constraintEnd_toStartOf="@id/contact_us_tv" app:layout_constraintTop_toTopOf="@id/contact_us_tv">
  </View>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x11" android:id="@id/forget_pwd_tv" android:layout_width="-2" android:layout_height="@dimen/dp_30" android:layout_marginTop="12dp" android:text="@string/forget_password /* "Forget password" */" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintEnd_toStartOf="@id/line" app:layout_constraintTop_toBottomOf="@id/pwd_edt">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:enabled="false" android:textSize="@dimen/dp_18" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/next_btn" android:background="@drawable/bg_login_next" android:layout_width="0dp" android:layout_height="@dimen/dp_48" android:layout_marginLeft="@dimen/dp_57" android:layout_marginRight="@dimen/dp_57" android:layout_marginBottom="@dimen/dp_175" android:text="@string/login /* "Log in" */" android:layout_marginHorizontal="@dimen/dp_57" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintWidth_max="@dimen/dp_260">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_rank_contribute_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_rank_contribute_list_0" android:layout_width="-1" android:layout_height="-1">
  <com.kiyo.mobile.ui.widget.TopCropImageView android:id="@id/iv_bg" android:layout_width="-1" android:layout_height="-1" android:scaleType="0">
  </com.kiyo.mobile.ui.widget.TopCropImageView>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/view_pager" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
  <LinearLayout android:gravity="0x10" android:orientation="0" android:id="@id/layoutTitleBar" android:layout_width="-1" android:layout_height="50dp" android:layout_marginTop="25dp" app:layout_constraintTop_toTopOf="0">
    <ImageView android:layout_gravity="0x10" android:id="@id/imageBack" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/arrow_left_white" android:scaleType="6" android:layout_marginStart="10dp">
    </ImageView>
    <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/magic_indicator" android:layout_width="0dp" android:layout_height="50dp" android:layout_weight="1" android:layout_marginStart="12dp" android:layout_marginEnd="8dp">
    </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
    <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x11" android:id="@id/iv_reward" android:layout_width="50dp" android:layout_height="50dp" android:src="@mipmap/ic_rank_contribute_reward" android:scaleType="7" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
    </androidx.appcompat.widget.AppCompatImageView>
  </LinearLayout>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_8" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_reward" android:paddingLeft="@dimen/dp_3" android:paddingTop="@dimen/dp_2" android:paddingRight="@dimen/dp_3" android:paddingBottom="@dimen/dp_2" android:visibility="2" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_80" android:minWidth="@dimen/dp_35" android:text="@string/reward_description /* "Reward" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginEnd="@dimen/dp_15" android:paddingHorizontal="@dimen/dp_3" android:paddingVertical="@dimen/dp_2" app:d_radius="@dimen/dp_12" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:solidColor="#ffff9900">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.constraintlayout.widget.Group android:id="@id/group_area" android:visibility="2" android:layout_width="-2" android:layout_height="-2" app:constraint_referenced_ids="tv_area_name, iv_flip">
  </androidx.constraintlayout.widget.Group>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_area_name" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_12" android:text="@string/global /* "Global" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginEnd="@dimen/dp_6" app:layout_constraintBottom_toBottomOf="@id/layoutTitleBar" app:layout_constraintEnd_toStartOf="@id/iv_flip">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_flip" android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/ic_rank_contribute_close" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/tv_area_name" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/tv_area_name">
  </androidx.appcompat.widget.AppCompatImageView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_ranking_chat_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_ranking_chat_list_0" android:layout_width="-1" android:layout_height="-1">
  <RelativeLayout android:background="@drawable/icon_ranking_chat_title_second" android:layout_width="-1" android:layout_height="-2">
    <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:leftImgRes="@drawable/arrow_left_white" app:title="@string/contribute_text /* "Contribution list" */" app:titleColor="@color/white /* #FFFFFFFF */" app:titleSize="@dimen/dp_17" style="@style/AppToolBar_style">
    </com.juxiao.androidx.widget.AppToolBar>
    <LinearLayout android:gravity="0x11" android:layout_width="-1" android:layout_height="64dp" android:layout_below="@id/toolbar">
      <androidx.appcompat.widget.AppCompatButton android:textSize="@dimen/dp_14" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/top_ranking_bt" android:background="@drawable/icon_ranking_chat_select" android:layout_width="-2" android:layout_height="-1" android:minWidth="113dp" android:text="@string/wealth_list /* "Wealth" */" android:textAllCaps="false">
      </androidx.appcompat.widget.AppCompatButton>
      <androidx.appcompat.widget.AppCompatButton android:textSize="@dimen/dp_14" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/charm_ranking_bt" android:background="@color/transparent /* #00000000 */" android:layout_width="-2" android:layout_height="-1" android:minWidth="113dp" android:text="@string/charm_list /* "Charm" */" android:textAllCaps="false">
      </androidx.appcompat.widget.AppCompatButton>
    </LinearLayout>
  </RelativeLayout>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/viewPager" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</LinearLayout>
```

## res/layout/activity_reset_pwd.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_reset_pwd_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:title="@string/reset_login_password /* "Reset Password" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="-1">
    <androidx.constraintlayout.widget.ConstraintLayout android:orientation="1" android:paddingLeft="@dimen/dp_33" android:paddingTop="@dimen/dp_35" android:paddingRight="@dimen/dp_33" android:layout_width="-1" android:layout_height="-1" android:paddingHorizontal="@dimen/dp_33">
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_phone_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_110" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
      </com.juxiao.androidx.widget.DrawableTextView>
      <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_27" android:layout_height="@dimen/dp_18" android:layout_centerVertical="true" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_11" app:layout_constraintBottom_toBottomOf="@id/tv_phone_county_code" app:layout_constraintStart_toStartOf="@id/dt_phone_item" app:layout_constraintTop_toTopOf="@id/tv_phone_county_code">
      </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_phone_county_code" android:layout_width="-2" android:layout_height="0dp" android:textDirection="5" android:paddingStart="@dimen/dp_7" android:paddingEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/iv_national_flag" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_line" android:background="@color/color_ffcecece /* #FFCECECE */" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_10" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/tv_phone_county_code" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
      </View>
      <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/phone_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_phone /* "Please enter phone number" */" android:maxLines="1" android:maxLength="20" android:inputType="0x3" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_4" android:autofillHints="@string/input_phone /* "Please enter phone number" */" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintEnd_toEndOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/view_line" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
      </androidx.appcompat.widget.AppCompatEditText>
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_verify_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_18" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_phone_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
      </com.juxiao.androidx.widget.DrawableTextView>
      <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/code_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/please_input_verify_code /* "Please enter code" */" android:maxLines="1" android:singleLine="true" android:maxLength="6" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x2" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_10" android:autofillHints="@string/please_input_verify_code /* "Please enter code" */" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toStartOf="@id/code_get_tv" app:layout_constraintStart_toStartOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item">
      </androidx.appcompat.widget.AppCompatEditText>
      <com.juxiao.androidx.widget.DrawableTextView android:textColor="#ffa16c2f" android:gravity="0x11" android:id="@id/code_get_tv" android:layout_width="@dimen/dp_76" android:layout_height="@dimen/dp_32" android:minWidth="@dimen/dp_50" android:text="@string/send /* "Send" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_12" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toEndOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item" app:solidColor="#ffffefd3">
      </com.juxiao.androidx.widget.DrawableTextView>
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_pwd_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_18" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_verify_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
      </com.juxiao.androidx.widget.DrawableTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x800003" android:id="@id/tv_pwd_title" android:layout_width="@dimen/dp_140" android:layout_height="-2" android:text="@string/new_pwd_tip /* "Set password" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/dt_pwd_item" app:layout_constraintStart_toStartOf="@id/dt_pwd_item" app:layout_constraintTop_toTopOf="@id/dt_pwd_item">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x800013" android:id="@id/input_new_pwd_edt" android:background="@res/0x00000000" android:paddingLeft="@dimen/dp_20" android:paddingRight="@dimen/dp_20" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_pwd /* "Input password" */" android:maxLength="12" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x1" android:textDirection="5" android:paddingHorizontal="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/dt_pwd_item" app:layout_constraintEnd_toEndOf="@id/dt_pwd_item" app:layout_constraintStart_toEndOf="@id/tv_pwd_title" app:layout_constraintTop_toTopOf="@id/dt_pwd_item">
      </androidx.appcompat.widget.AppCompatEditText>
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_new_pwd_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_18" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_pwd_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
      </com.juxiao.androidx.widget.DrawableTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_14" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_new_pwd_title" android:layout_width="@dimen/dp_140" android:layout_height="-2" android:text="@string/ensure_new_pwd /* "Confirm" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/dt_new_pwd_item" app:layout_constraintStart_toStartOf="@id/dt_new_pwd_item" app:layout_constraintTop_toTopOf="@id/dt_new_pwd_item">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x800013" android:id="@id/input_pwd_ensure_edt" android:background="@res/0x00000000" android:paddingLeft="@dimen/dp_20" android:paddingRight="@dimen/dp_20" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/confirm_password /* "Enter your password again" */" android:maxLength="12" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x1" android:textDirection="5" android:paddingHorizontal="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/dt_new_pwd_item" app:layout_constraintEnd_toEndOf="@id/dt_new_pwd_item" app:layout_constraintStart_toEndOf="@id/tv_new_pwd_title" app:layout_constraintTop_toTopOf="@id/dt_new_pwd_item">
      </androidx.appcompat.widget.AppCompatEditText>
      <androidx.appcompat.widget.AppCompatButton android:enabled="false" android:textSize="@dimen/dp_15" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/commit_btn" android:background="@drawable/bg_login_next" android:layout_width="-1" android:layout_height="@dimen/dp_45" android:layout_marginTop="@dimen/dp_80" android:text="@string/submit /* "Submit" */" android:textAllCaps="false" android:textDirection="5" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_new_pwd_item">
      </androidx.appcompat.widget.AppCompatButton>
    </androidx.constraintlayout.widget.ConstraintLayout>
  </androidx.core.widget.NestedScrollView>
</LinearLayout>
```

## res/layout/activity_room_chat.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:id="@id/ll_body" android:tag="layout/activity_room_chat_0" android:layout_width="-1" android:layout_height="-1">
  <LinearLayout android:layout_gravity="0x50" android:orientation="1" android:background="@drawable/shape_r_10_color_white_semicircle" android:layout_width="-1" android:layout_height="@dimen/dp_487">
    <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasLine="true" app:isImmersive="false" app:leftImageState="0x8" app:title="Message" app:titleColor="@color/text_1A1A1A /* #FF1A1A1A */" app:titleSize="@dimen/dp_16" style="@style/AppToolBar_style">
    </com.juxiao.androidx.widget.AppToolBar>
    <androidx.fragment.app.FragmentContainerView android:id="@id/fl_room_chat_container" android:layout_width="-1" android:layout_height="-1">
    </androidx.fragment.app.FragmentContainerView>
  </LinearLayout>
</FrameLayout>
```

## res/layout/activity_room_finished.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.core.widget.NestedScrollView xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:id="@id/live_finish_layout" android:tag="layout/activity_room_finished_0" android:layout_width="-1" android:layout_height="-1" android:fillViewport="true" android:overScrollMode="2">
  <LinearLayout android:gravity="0x1" android:orientation="1" android:layout_width="-1" android:layout_height="-1">
    <androidx.appcompat.widget.AppCompatImageView android:layout_width="-1" android:layout_height="-2" android:src="@mipmap/ic_room_video_finish" android:scaleType="1" android:contentDescription="@res/0x00000000">
    </androidx.appcompat.widget.AppCompatImageView>
    <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/avatar" android:layout_width="@dimen/dp_90" android:layout_height="@dimen/dp_90" android:layout_marginTop="@dimen/dp_12" android:scaleType="6">
    </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/nick" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_12" android:maxLength="11" android:drawablePadding="5dp">
    </androidx.appcompat.widget.AppCompatTextView>
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_30" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x1" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_20" android:layout_marginTop="@dimen/dp_40" android:layout_marginRight="@dimen/dp_20" android:layout_marginBottom="@dimen/dp_40" android:text="@string/room_finish_offline /* "-Live broadcast is over-" */" android:layout_marginHorizontal="@dimen/dp_20">
    </androidx.appcompat.widget.AppCompatTextView>
    <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_15" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/home_page_btn" android:layout_width="@dimen/dp_290" android:layout_height="@dimen/dp_45" android:text="@string/live_finish_add_attention /* "+ Follow" */" app:angle="270" app:d_radius="@dimen/dp_25" app:drawableType="0" app:endColor="@color/color_FFE99A29 /* #FFE99A29 */" app:iconGravity="0x2" app:startColor="@color/color_FFFFC876 /* #FFFFC876 */">
    </com.juxiao.androidx.widget.DrawableTextView>
    <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_15" android:textColor="@color/color_bt_text /* #FFB96A1B */" android:gravity="0x11" android:id="@id/open_user_info_tv" android:background="@mipmap/icon_fd8534_shape" android:layout_width="290dp" android:layout_height="45dp" android:layout_marginTop="15dp" android:text="@string/access_users_home_pager /* "Visit homepage" */" app:d_radius="@dimen/dp_25" app:solidColor="@color/transparent /* #00000000 */" app:strikeColor="@color/color_bt_text /* #FFB96A1B */" app:strikeWidth="@dimen/dp_1">
    </com.juxiao.androidx.widget.DrawableTextView>
    <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_15" android:textColor="@color/color_bt_text /* #FFB96A1B */" android:gravity="0x11" android:id="@id/close_tv" android:background="@mipmap/icon_finish_close_bg" android:layout_width="290dp" android:layout_height="45dp" android:layout_marginTop="15dp" android:text="@string/close_text /* "Close" */" app:angle="270" app:d_radius="@dimen/dp_25" app:drawableType="0" app:endColor="#fffff6e7" app:startColor="#fffff6e7">
    </com.juxiao.androidx.widget.DrawableTextView>
    <RelativeLayout android:id="@id/rlMore" android:visibility="2" android:layout_width="-1" android:layout_height="-2" android:layout_marginTop="@dimen/dp_25">
      <RelativeLayout android:gravity="0x11" android:id="@id/ll_more" android:layout_width="-1" android:layout_height="-2">
        <androidx.appcompat.widget.AppCompatImageView android:id="@id/left" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_10" android:src="@drawable/bg_room_video_finish_more_left" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_10">
        </androidx.appcompat.widget.AppCompatImageView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/color_black_ff333333 /* #FF333333 */" android:id="@id/tv_more" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_finish_more /* "More recommendations" */" android:layout_alignParentBottom="true" android:layout_toEndOf="@id/left">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatImageView android:layout_width="-2" android:layout_height="-2" android:src="@drawable/bg_room_video_finish_more_right" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_10" android:layout_toEndOf="@id/tv_more">
        </androidx.appcompat.widget.AppCompatImageView>
      </RelativeLayout>
      <androidx.recyclerview.widget.RecyclerView android:id="@id/recycler_view" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="-2" android:layout_marginTop="@dimen/dp_12" android:layout_below="@id/ll_more" android:paddingHorizontal="@dimen/dp_15" app:layoutManager="androidx.recyclerview.widget.GridLayoutManager" app:spanCount="2">
      </androidx.recyclerview.widget.RecyclerView>
    </RelativeLayout>
  </LinearLayout>
</androidx.core.widget.NestedScrollView>
```

## res/layout/activity_room_play_tip.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_room_play_tip_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:hasRightTitle="true" app:rightTitle="@string/save /* "Save" */" app:rightTitleColor="@color/color_1A1A1A /* #FF1A1A1A */" app:title="@string/enter_room_tips /* "Room tips" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_12" android:textColor="@color/color_CCCCCC /* #FFCCCCCC */" android:gravity="0x10" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_30" android:text="@string/enter_room_play_tips /* "tips: The user can see this tip after entering the room" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_15">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/text_size_15" android:textColorHint="@color/color_999999 /* #FF999999 */" android:gravity="0x800003" android:id="@id/et_room_play" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_20" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_20" android:layout_width="-1" android:layout_height="-1" android:hint="@string/please_input_content /* "Please enter content" */" android:maxLength="300" android:textDirection="5" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_20">
  </androidx.appcompat.widget.AppCompatEditText>
</LinearLayout>
```

## res/layout/activity_room_seelct_background.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/room_bg /* "Theme" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_12" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_custom" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_6" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_6" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_8" android:text="@string/custom_back_image /* "Customize" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_11" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_6" app:d_radius="@dimen/dp_20" app:drawableType="0" app:endColor="@color/color_ffff5284 /* #FFFF5284 */" app:layout_constraintBottom_toBottomOf="@id/toolbar" app:layout_constraintEnd_toEndOf="0" app:startColor="@color/color_ffff7e73 /* #FFFF7E73 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:padding="@dimen/dp_6" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_room_setting.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_room_setting_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightTitle="true" app:rightTitle="@string/save /* "Save" */" app:rightTitleColor="@color/color_bt_text /* #FFB96A1B */" app:rightTitleSize="@dimen/dp_17" app:title="@string/room_setting /* "Room setting" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="-1" android:fillViewport="true" android:overScrollMode="2">
    <LinearLayout android:orientation="1" android:layout_width="-1" android:layout_height="-2">
      <RelativeLayout android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_14" android:paddingHorizontal="@dimen/dp_15">
        <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_666666 /* #FF666666 */" android:id="@id/name_text" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_name /* "Room name" */" android:layout_centerVertical="true">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/text_color_primary /* #FF333333 */" android:textColorHint="@color/text_color_secondary /* #FF999999 */" android:id="@id/name_edit" android:background="@res/0x00000000" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="-1" android:hint="@string/please_set_room_title /* "Please set the room title" */" android:maxLength="15" android:textCursorDrawable="@res/0x00000000" android:layout_marginStart="15dp" android:layout_toEndOf="@id/name_text" android:paddingHorizontal="@dimen/dp_15">
        </androidx.appcompat.widget.AppCompatEditText>
      </RelativeLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <RelativeLayout android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:paddingHorizontal="@dimen/dp_15">
        <androidx.appcompat.widget.AppCompatTextView android:textSize="14dp" android:textColor="@color/color_666666 /* #FF666666 */" android:id="@id/pwd_text" android:layout_width="-2" android:layout_height="-2" android:text="@string/password /* "Password" */" android:layout_centerVertical="true">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/text_color_primary /* #FF333333 */" android:textColorHint="@color/text_color_secondary /* #FF999999 */" android:id="@id/pwd_edit" android:background="@res/0x00000000" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="-1" android:hint="@string/please_set_room_password /* "Please set the room password" */" android:maxLength="8" android:inputType="0x2" android:textCursorDrawable="@res/0x00000000" android:layout_marginStart="@dimen/dp_15" android:layout_toEndOf="@id/pwd_text" android:paddingHorizontal="@dimen/dp_15">
        </androidx.appcompat.widget.AppCompatEditText>
      </RelativeLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:id="@id/bg_layout" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginTop="@dimen/dp_14" android:text="@string/room_background /* "Theme" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <FrameLayout android:id="@id/fl_avatar_mode" android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="@dimen/dp_60">
        <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/room_avatar /* "Cover Photo of the Room" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
        </androidx.appcompat.widget.AppCompatTextView>
      </FrameLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <FrameLayout android:id="@id/fl_micro_mode" android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="@dimen/dp_60">
        <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/mic_mode /* "Mic Mode" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:layout_gravity="0x800015" android:id="@id/tv_seats" android:layout_width="-2" android:layout_height="-2" android:includeFontPadding="false" android:textDirection="5" android:layout_marginEnd="@dimen/dp_38">
        </androidx.appcompat.widget.AppCompatTextView>
      </FrameLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <RelativeLayout android:id="@id/rl_small_gift_effect" android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="@dimen/dp_60">
        <TextView android:textColor="@color/text_color_primary /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/user_is_special_effects /* "Small gift special effects" */" android:layout_centerVertical="true" android:layout_marginStart="15dp">
        </TextView>
        <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="#ffffffff" android:id="@id/sb_small_gift_effect" android:layout_width="-2" android:layout_height="-2" android:checked="false" android:layout_centerVertical="true" android:layout_alignParentEnd="true" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" style="@style/SwitchButtonStyle">
        </com.kyleduo.switchbutton.SwitchButton>
      </RelativeLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <RelativeLayout android:background="@color/white /* #FFFFFFFF */" android:layout_width="-1" android:layout_height="@dimen/dp_60">
        <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_open_screen /* "Open the chat zone" */" android:layout_centerVertical="true" android:layout_marginStart="15dp">
        </androidx.appcompat.widget.AppCompatTextView>
        <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="#ffffffff" android:id="@id/sb_block_chat_zone" android:layout_width="-2" android:layout_height="-2" android:checked="false" android:layout_centerVertical="true" android:layout_alignParentEnd="true" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="8dp" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" style="@style/SwitchButtonStyle">
        </com.kyleduo.switchbutton.SwitchButton>
      </RelativeLayout>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:id="@id/manager_layout" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/room_manager_list /* "Room manager" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:id="@id/black_layout" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/room_black_list /* "Room blacklist" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/text_color_primary /* #FF333333 */" android:gravity="0x10" android:id="@id/rl_room_tip" android:background="@color/white /* #FFFFFFFF */" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/enter_room_tips /* "Room tips" */" android:drawableEnd="@drawable/arrow_right" android:paddingHorizontal="@dimen/dp_15">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:background="@color/line_color /* #FFEEEEEE */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_15" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textCol
```

## res/layout/activity_room_settings_by_audience.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_room_settings_by_audience_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:title="@string/live_room_setting /* "Room setting" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="-1" android:fillViewport="true">
    <androidx.constraintlayout.widget.ConstraintLayout android:layout_width="-1" android:layout_height="-1">
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_all_notices" android:background="@color/color_fffcfcfc /* #FFFCFCFC */" android:layout_width="-1" android:layout_height="@dimen/dp_62" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
      </com.juxiao.androidx.widget.DrawableTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_settings_all_notices_title /* "All notifications" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/tv_all_notices" app:layout_constraintStart_toStartOf="@id/tv_all_notices" app:layout_constraintTop_toTopOf="@id/tv_all_notices">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_all_notices" android:tag="binding_1" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" app:layout_constraintBottom_toBottomOf="@id/tv_all_notices" app:layout_constraintEnd_toEndOf="@id/tv_all_notices" app:layout_constraintTop_toTopOf="@id/tv_all_notices" style="@style/SwitchButtonStyle">
      </com.kyleduo.switchbutton.SwitchButton>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_settings_coin_return_notice /* "Lucky Gift Notification" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/view_coin_return_notice_divider" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_all_notices">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_coin_return_notice" android:tag="binding_2" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" app:layout_constraintBottom_toBottomOf="@id/view_coin_return_notice_divider" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toBottomOf="@id/tv_all_notices" style="@style/SwitchButtonStyle">
      </com.kyleduo.switchbutton.SwitchButton>
      <View android:id="@id/view_coin_return_notice_divider" android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_62" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_all_notices">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_width="-2" android:layout_height="-2" android:text="@string/room_settings_gift_announcement /* "Gift Announcement" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/view_gift_announcement_divider" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_coin_return_notice_divider">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_gift_announcement" android:tag="binding_3" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" app:layout_constraintBottom_toBottomOf="@id/view_gift_announcement_divider" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toBottomOf="@id/view_coin_return_notice_divider" style="@style/SwitchButtonStyle">
      </com.kyleduo.switchbutton.SwitchButton>
      <View android:id="@id/view_gift_announcement_divider" android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_62" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_coin_return_notice_divider">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_room_entry_information" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_22" android:text="@string/room_settings_entry_information /* "Room entry information" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_gift_announcement_divider">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_room_entry_information" android:tag="binding_4" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" app:layout_constraintBottom_toBottomOf="@id/tv_room_entry_information" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/tv_room_entry_information" style="@style/SwitchButtonStyle">
      </com.kyleduo.switchbutton.SwitchButton>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/tv_room_entry_information_tips" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_12" android:layout_marginRight="@dimen/dp_15" android:text="@string/room_settings_entry_information_tips /* "Including room entry barrage, room entry banner and car special effects." */" android:includeFontPadding="false" android:lineSpacingExtra="@dimen/dp_4" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_room_entry_information">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_room_entry_information_divider" android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_room_entry_information_tips">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_gift_effect" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_22" android:text="@string/room_settings_gift_effect /* "Gift special effects" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_room_entry_information_divider">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_gift_effect" android:tag="binding_5" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackColor="@color/selector_room_settings" app:kswTextAdjust="-2dp" app:kswTextExtra="@dimen/dp_8" app:kswTextOff="@string/close_room_effect /* "OFF" */" app:kswTextOn="@string/open_room_effect /* "ON" */" app:kswThumbColor="@color/white /* #FFFFFFFF */" app:layout_constraintBottom_toBottomOf="@id/tv_gift_effect" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/tv_gift_effect" style="@style/SwitchButtonStyle">
      </com.kyleduo.switchbutton.SwitchButton>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/tv_gift_effect_tips" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_12" android:layout_marginRight="@dimen/dp_15" android:text="@string/room_settings_gift_effect_tips /* "Including gift trajectory and gift special effects." */" android:includeFontPadding="false" android:lineSpacingExtra="@dimen/dp_4" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_gift_effect">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_gift_effect_divider" android:background="@color/color_f5f5f5 /* #FFF5F5F5 */" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_gift_effect_tips">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_public_screen_news" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_22" android:text="@string/room_settings_public_screen_news /* "Game notifications" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_15" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_gift_effect_divider">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.kyleduo.switchbutton.SwitchButton android:textSize="@dimen/dp_16" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/sb_public_screen_news" android:tag="binding_6" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_3" app:kswBackCol
```

## res/layout/activity_room.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" android:tag="layout/activity_room_0" android:layout_width="-1" android:layout_height="-1">
  <androidx.fragment.app.FragmentContainerView android:id="@id/main_container" android:layout_width="-1" android:layout_height="-1">
  </androidx.fragment.app.FragmentContainerView>
  <View android:id="@id/place_holder" android:focusable="true" android:clickable="true" android:layout_width="-1" android:layout_height="-1" android:layout_marginBottom="@dimen/dp_55">
  </View>
</FrameLayout>
```

## res/layout/activity_scan_local_music_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="-1">
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/image_bg" android:layout_width="-1" android:layout_height="-1" android:src="@mipmap/bg_room_audio_default" android:scaleType="6" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasLine="true" app:hasRightImg="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:leftImgRes="@drawable/arrow_left_white" app:lineColor="@color/white_alpha_10 /* #1AFFFFFF */" app:rightImageState="0x0" app:title="@string/music_my_local /* "My local music" */" app:titleColor="@color/white /* #FFFFFFFF */" app:titleSize="@dimen/dp_18" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:gravity="0x11" android:id="@id/iv_refresh_btn" android:layout_width="@dimen/dp_24" android:layout_height="@dimen/dp_24" android:layout_marginBottom="@dimen/dp_10" android:src="@drawable/icon_music_refresh" android:scaleType="6" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/toolbar" app:layout_constraintEnd_toEndOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:orientation="1" android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/srl_base_refresh" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_base_list" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_search_room.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_search_room_0" android:layout_width="-1" android:layout_height="-1">
  <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x10" android:id="@id/iv_back" android:padding="@dimen/dp_12" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/arrow_left_black" app:layout_constraintBottom_toBottomOf="@id/search_edit" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/search_edit">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/text_color_primary /* #FF333333 */" android:textColorHint="@color/text_color_secondary /* #FF999999 */" android:ellipsize="3" android:id="@id/search_edit" android:background="@drawable/bg_search_edit" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_48" android:layout_marginLeft="@dimen/dp_5" android:layout_marginTop="@dimen/dp_32" android:layout_marginRight="@dimen/dp_5" android:hint="@string/search_hint /* "Search for nick/ID/title" */" android:lines="1" android:maxLength="20" android:drawablePadding="@dimen/dp_6" android:layout_weight="1" android:inputType="0x1" android:textCursorDrawable="@res/0x00000000" android:drawableStart="@mipmap/icon_little_search" android:textDirection="5" android:textAlignment="5" android:layout_marginHorizontal="@dimen/dp_5" android:paddingHorizontal="@dimen/dp_15" android:autofillHints="@string/search_hint /* "Search for nick/ID/title" */" app:layout_constraintEnd_toStartOf="@id/tv_cancel" app:layout_constraintStart_toEndOf="@id/iv_back" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/grey /* #FF333333 */" android:gravity="0x11" android:layout_gravity="0x10" android:id="@id/tv_cancel" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-2" android:layout_height="@dimen/dp_48" android:text="@string/pk_search /* "Search" */" android:paddingHorizontal="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/search_edit" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/search_edit">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.constraintlayout.widget.Group android:id="@id/group_search_history" android:visibility="2" android:layout_width="-2" android:layout_height="-2" app:constraint_referenced_ids="tv_search_history_title, iv_search_clear_history, flow_search">
  </androidx.constraintlayout.widget.Group>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/tv_search_history_title" android:padding="@dimen/dp_5" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_5" android:text="@string/search_history_text /* "Historical search" */" android:layout_marginStart="@dimen/dp_12" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/search_edit">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_search_clear_history" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/ic_search_clear" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/tv_search_history_title" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/tv_search_history_title">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.international.widget.tags.RtlTagFlowLayout android:id="@id/flow_search" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_5" android:layout_marginRight="@dimen/dp_5" android:layout_marginHorizontal="@dimen/dp_5" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_search_history_title">
  </com.juxiao.androidx.international.widget.tags.RtlTagFlowLayout>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_marginTop="@dimen/dp_8" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/flow_search">
    <androidx.recyclerview.widget.RecyclerView android:id="@id/recycler_view" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
    </androidx.recyclerview.widget.RecyclerView>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_select_country_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="0" android:paddingLeft="@dimen/dp_15" android:paddingRight="@dimen/dp_15" android:layout_width="-1" android:layout_height="@dimen/dp_55" android:paddingHorizontal="@dimen/dp_15">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:layout_gravity="0x800013" android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_26" android:layout_height="@dimen/dp_18" android:contentDescription="@res/0x00000000">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_15" android:textColor="@color/color_333333 /* #FF333333 */" android:layout_gravity="0x800013" android:id="@id/tv_country_area" android:layout_width="-2" android:layout_height="-2" android:layout_marginStart="@dimen/dp_40">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x800015" android:layout_width="-2" android:layout_height="-2" android:src="@drawable/arrow_right" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <View android:layout_gravity="0x50" android:background="@color/color_ffebebeb /* #FFEBEBEB */" android:layout_width="-1" android:layout_height="@dimen/dp_half">
  </View>
</FrameLayout>
```

## res/layout/activity_settings.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_settings_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:title="@string/setting /* "Setting" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_language" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/menu_language /* "Language" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:drawableEndCompat="@drawable/arrow_right" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/binding_ll" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/account_tip /* "Account" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:drawableEndCompat="@drawable/arrow_right" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/rly_password" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/reset_password /* "Reset Password" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:drawableEndCompat="@drawable/arrow_right" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/clear_cache_ll" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/setting_clears /* "Clear Cache" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:drawableEndCompat="@drawable/arrow_right" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <LinearLayout android:gravity="0x10" android:orientation="0" android:id="@id/about_me_ll" android:paddingLeft="16dp" android:paddingRight="16dp" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:paddingHorizontal="16dp">
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:layout_width="0dp" android:layout_height="-1" android:text="@string/setting_about_us /* "About Us" */" android:layout_weight="1">
    </androidx.appcompat.widget.AppCompatTextView>
    <androidx.appcompat.widget.AppCompatTextView android:textSize="12sp" android:textColor="#ffcecece" android:id="@id/version_tv" android:layout_width="-2" android:layout_height="-2" android:text="" android:layout_marginEnd="8dp">
    </androidx.appcompat.widget.AppCompatTextView>
    <androidx.appcompat.widget.AppCompatImageView android:layout_width="@dimen/dp_8" android:layout_height="-2" android:src="@drawable/arrow_right" android:contentDescription="@res/0x00000000">
    </androidx.appcompat.widget.AppCompatImageView>
  </LinearLayout>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/user_agreement_ll" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:text="@string/user_greement /* "User Agreement" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:drawableEndCompat="@drawable/arrow_right" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/color_FFB96A1B /* #FFB96A1B */" android:gravity="0x11" android:id="@id/logout_tv" android:background="@drawable/shape_border_bg" android:layout_width="-1" android:layout_height="@dimen/dp_50" android:layout_margin="@dimen/dp_30" android:text="@string/setting_logout /* "Sign out" */">
  </androidx.appcompat.widget.AppCompatTextView>
</LinearLayout>
```

## res/layout/activity_share_to_fans.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_share_to_fans_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/share_to_everywhere /* "Share to" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_search_background" android:layout_width="-1" android:layout_height="@dimen/dp_56" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:solidColor="@color/color_fffcfcfc /* #FFFCFCFC */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColor="@color/color_333333 /* #FF333333 */" android:textColorHint="@color/color_CCCCCC /* #FFCCCCCC */" android:id="@id/et_search_input" android:background="@drawable/shape_r_16_f2f2f2" android:paddingLeft="@dimen/dp_9" android:paddingRight="@dimen/dp_9" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_32" android:hint="@string/share_search_hint /* "Search by ID/Name" */" android:maxLength="16" android:drawablePadding="@dimen/dp_9" android:inputType="0x1" android:drawableStart="@mipmap/ic_share_search" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" android:paddingHorizontal="@dimen/dp_9" app:layout_constraintBottom_toBottomOf="@id/tv_search_background" app:layout_constraintEnd_toStartOf="@id/tv_search" app:layout_constraintStart_toStartOf="@id/tv_search_background" app:layout_constraintTop_toBottomOf="@id/toolbar" app:layout_constraintTop_toTopOf="@id/tv_search_background">
  </androidx.appcompat.widget.AppCompatEditText>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x11" android:layout_gravity="0x10" android:id="@id/tv_search" android:layout_width="-2" android:layout_height="@dimen/dp_48" android:text="@string/pk_search /* "Search" */" android:paddingStart="@dimen/dp_12" android:paddingEnd="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/et_search_input" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/et_search_input">
  </androidx.appcompat.widget.AppCompatTextView>
  <com.tongdaxing.erban.libcommon.common.widget.StatusLayout android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_marginBottom="@dimen/dp_18" app:layout_constraintBottom_toTopOf="@id/tv_share" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_search_background">
    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout android:id="@id/common_id_swipe_refresh_layout" android:layout_width="-1" android:layout_height="-1">
      <androidx.recyclerview.widget.RecyclerView android:id="@id/common_id_recycler_view" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2">
      </androidx.recyclerview.widget.RecyclerView>
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
  </com.tongdaxing.erban.libcommon.common.widget.StatusLayout>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_15" android:textColor="@color/selector_share_to_fans" android:gravity="0x11" android:id="@id/tv_share" android:background="@drawable/selector_share_to_fans" android:padding="@dimen/dp_0" android:layout_width="-1" android:layout_height="@dimen/dp_50" android:layout_marginLeft="@dimen/dp_46" android:layout_marginRight="@dimen/dp_46" android:layout_marginBottom="@dimen/dp_36" android:text="@string/share_text /* "Share" */" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_46" app:layout_constraintBottom_toBottomOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_share_to_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="@dimen/dp_80">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_avatar" android:layout_width="@dimen/dp_48" android:layout_height="@dimen/dp_48" android:layout_marginStart="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:id="@id/tv_nick" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_20" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" android:layout_marginEnd="@dimen/dp_96" app:layout_constraintEnd_toStartOf="@id/iv_choice_state" app:layout_constraintStart_toEndOf="@id/iv_avatar" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_12" android:textColor="@color/color_ffadadad /* #FFADADAD */" android:id="@id/tv_ids" android:layout_width="0dp" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_16" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" android:layout_marginEnd="@dimen/dp_32" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toStartOf="@id/iv_choice_state" app:layout_constraintStart_toEndOf="@id/iv_avatar">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_choice_state" android:layout_width="@dimen/dp_18" android:layout_height="@dimen/dp_18" android:layout_marginEnd="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <View android:background="#fff6f7f9" android:layout_width="-1" android:layout_height="@dimen/dp_1" android:layout_marginStart="@dimen/dp_88" android:layout_marginEnd="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="0">
  </View>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_user_info_modify.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:tag="layout/activity_user_info_modify_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasLine="true" app:title="@string/edit /* "Edit" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="-1" android:fillViewport="true">
    <androidx.constraintlayout.widget.ConstraintLayout android:clipChildren="false" android:clipToPadding="false" android:layout_width="-1" android:layout_height="-1">
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x10" android:id="@id/avatar_text_view" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:layout_marginTop="@dimen/dp_8" android:text="@string/avatar /* "Avatar" */" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/civ_avatar" android:layout_width="@dimen/dp_40" android:layout_height="@dimen/dp_40" android:src="@drawable/nim_avatar_default" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/avatar_text_view" app:layout_constraintEnd_toStartOf="@id/avatar_next_image_view" app:layout_constraintTop_toTopOf="@id/avatar_text_view">
      </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
      <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/avatar_next_image_view" android:layout_width="@dimen/dp_8" android:layout_height="-2" android:src="@drawable/arrow_right" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/avatar_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/avatar_text_view">
      </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
      <View android:id="@id/view_layout_avatar" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/avatar_text_view">
      </View>
      <View android:id="@id/view_layout_photos" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginTop="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/user_album_text_view">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x800013" android:id="@id/nick_text_view" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:text="@string/nick /* "Nickname" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_layout_photos">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800015" android:id="@id/tv_nick" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_56" android:drawablePadding="@dimen/dp_12" android:layout_weight="1" android:drawableEnd="@drawable/arrow_right" android:textDirection="5" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/nick_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/nick_text_view" app:layout_constraintTop_toTopOf="@id/nick_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_layout_nick" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/nick_text_view">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x11" android:id="@id/sex_text_view" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:text="@string/gender /* "Gender" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/view_layout_nick">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800015" android:id="@id/tv_sex" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_56" android:drawablePadding="@dimen/dp_12" android:drawableEnd="@drawable/arrow_right" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/sex_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/sex_text_view" app:layout_constraintTop_toTopOf="@id/sex_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_layout_sex" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/sex_text_view">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x11" android:id="@id/birth_text_view" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:text="@string/birthday /* "Birthday" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/sex_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800015" android:id="@id/tv_birth" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_56" android:drawablePadding="@dimen/dp_12" android:drawableEnd="@drawable/arrow_right" android:textDirection="5" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/birth_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/birth_text_view" app:layout_constraintTop_toTopOf="@id/birth_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_layout_birth" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/birth_text_view">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x11" android:id="@id/country_text_view" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:text="@string/country_area /* "Country/Region" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/birth_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800015" android:id="@id/tv_country" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_56" android:drawablePadding="@dimen/dp_12" android:drawableEnd="@drawable/arrow_right" android:textDirection="5" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/country_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toEndOf="@id/country_text_view" app:layout_constraintTop_toTopOf="@id/country_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <View android:id="@id/view_layout_country" android:background="@color/common_divider_color /* #FFF7F7F7 */" android:layout_width="-1" android:layout_height="@dimen/dp_half" android:layout_marginLeft="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/country_text_view">
      </View>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:gravity="0x11" android:id="@id/signature_text_view" android:paddingLeft="@dimen/dp_16" android:paddingRight="@dimen/dp_16" android:layout_width="-2" android:layout_height="@dimen/dp_56" android:text="@string/signature /* "Signature" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_16" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/country_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_999999 /* #FF999999 */" android:gravity="0x800015" android:id="@id/tv_desc" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_16" android:layout_weight="1" android:textDirection="5" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintEnd_toStartOf="@id/signature_next_image_view" app:layout_constraintStart_toEndOf="@id/signature_text_view" app:layout_constraintTop_toTopOf="@id/signature_text_view">
      </androidx.appcompat.widget.AppCompatTextView>
      <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/signature_next_image_view" android:layout_width="@dimen/dp_8" android:layout_height="-2" android:src="@drawable/arrow_right" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_16" app:layout_constraintBottom_toBottomOf="@id/signature_text_view" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/signature_text_view">
      </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_252525 /* #FF252525 */" android:id="@id/tv_title" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_16" android:text="@string/album /* "Album" */" android:includeFo
```

## res/layout/activity_user_info.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_user_info_0" android:layout_width="-1" android:layout_height="-1">
  <com.kiyo.mobile.ui.widget.ObservableScrollView android:id="@id/scroll_view" android:layout_width="-1" android:layout_height="-1" android:fillViewport="true" android:overScrollMode="2">
    <androidx.constraintlayout.widget.ConstraintLayout android:layout_width="-1" android:layout_height="-1">
      <com.kiyo.mobile.ui.me.user.widget.BannerView android:id="@id/banner" android:layout_width="-1" android:layout_height="@dimen/dp_0" app:layout_constraintDimensionRatio="375:375" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
      </com.kiyo.mobile.ui.me.user.widget.BannerView>
      <com.kiyo.mobile.ui.me.user.widget.UserLiveView android:id="@id/card_live" android:visibility="2" android:layout_width="@dimen/dp_67" android:layout_height="@dimen/dp_26" android:layout_marginBottom="@dimen/dp_49" android:layout_marginEnd="@dimen/dp_23" app:cardCornerRadius="@dimen/dp_20" app:cardElevation="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/banner" app:layout_constraintEnd_toEndOf="0">
      </com.kiyo.mobile.ui.me.user.widget.UserLiveView>
      <androidx.legacy.widget.Space android:id="@id/space" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:layout_marginBottom="@dimen/dp_20" app:layout_constraintBottom_toBottomOf="@id/banner" app:layout_constraintEnd_toEndOf="@id/banner" app:layout_constraintStart_toStartOf="@id/banner">
      </androidx.legacy.widget.Space>
      <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_content" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:textDirection="5" app:drawableType="0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_bias="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/space" app:layout_constraintVertical_bias="0" app:leftTopRadius="@dimen/dp_16" app:rightTopRadius="@dimen/dp_16">
      </com.juxiao.androidx.widget.DrawableTextView>
      <View android:id="@id/vip_bg" android:background="@drawable/bg_user_info_vip_1" android:visibility="2" android:layout_width="0dp" android:layout_height="0dp" android:alpha="0.38" app:layout_constraintDimensionRatio="375:122" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/dt_content">
      </View>
      <androidx.legacy.widget.Space android:id="@id/iv_level_space" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:layout_marginTop="@dimen/dp_53" android:layout_marginStart="@dimen/dp_10" app:layout_constraintStart_toStartOf="@id/dt_content" app:layout_constraintTop_toTopOf="@id/dt_content">
      </androidx.legacy.widget.Space>
      <com.kiyo.mobile.ui.widget.WearPreviewView android:id="@id/iv_avatar" android:layout_width="@dimen/dp_106" android:layout_height="@dimen/dp_106" android:layout_marginStart="@dimen/dp_15" app:layout_constraintBottom_toBottomOf="@id/iv_level_space" app:layout_constraintStart_toStartOf="0">
      </com.kiyo.mobile.ui.widget.WearPreviewView>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_22" android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:id="@id/tv_nick" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_9" android:maxWidth="@dimen/dp_220" android:lines="1" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" app:layout_constraintEnd_toStartOf="@id/ll_adv_info" app:layout_constraintHorizontal_bias="0" app:layout_constraintHorizontal_chainStyle="2" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="@id/iv_level_space" app:layout_constraintWidth_max="-2">
      </androidx.appcompat.widget.AppCompatTextView>
      <LinearLayout android:gravity="0x10" android:orientation="0" android:id="@id/ll_adv_info" android:layout_width="-2" android:layout_height="-2" android:layout_marginEnd="@dimen/dp_10" app:layout_constraintBottom_toBottomOf="@id/tv_nick" app:layout_constraintEnd_toStartOf="@id/iv_noble_frame" app:layout_constraintStart_toEndOf="@id/tv_nick" app:layout_constraintTop_toTopOf="@id/tv_nick">
        <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_agent_flag" android:visibility="2" android:layout_width="@dimen/dp_26" android:layout_height="@dimen/dp_26" android:layout_marginLeft="@dimen/dp_8" android:src="@mipmap/ic_user_agent_flag" android:scaleType="1" android:adjustViewBounds="true" android:layout_marginStart="@dimen/dp_8">
        </androidx.appcompat.widget.AppCompatImageView>
        <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_agency_flag" android:visibility="2" android:layout_width="@dimen/dp_26" android:layout_height="@dimen/dp_26" android:layout_marginLeft="@dimen/dp_8" android:src="@mipmap/ic_user_guild_manager_flag" android:scaleType="1" android:adjustViewBounds="true" android:layout_marginStart="@dimen/dp_8">
        </androidx.appcompat.widget.AppCompatImageView>
      </LinearLayout>
      <com.opensource.svgaplayer.SVGAImageView android:id="@id/iv_noble_frame" android:visibility="2" android:layout_width="@dimen/dp_106" android:layout_height="@dimen/dp_105" android:layout_marginTop="@dimen/dp_6" android:scaleType="1" android:adjustViewBounds="true" android:layout_marginEnd="@dimen/dp_12" app:autoPlay="true" app:clearsAfterDetached="true" app:clearsAfterStop="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="@id/dt_content" app:loopCount="0">
      </com.opensource.svgaplayer.SVGAImageView>
      <com.kiyo.mobile.ui.widget.PrettyIDView android:textSize="@dimen/dp_14" android:textColor="@color/white /* #FFFFFFFF */" android:ellipsize="4" android:gravity="0x11" android:id="@id/tv_ids" android:paddingTop="@dimen/dp_0" android:paddingBottom="@dimen/dp_0" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_6" android:lines="1" android:singleLine="true" android:includeFontPadding="false" android:marqueeRepeatLimit="-1" android:textDirection="5" android:layout_marginStart="@dimen/dp_16" android:paddingVertical="@dimen/dp_0" app:layout_constraintEnd_toStartOf="@id/iv_noble_frame" app:layout_constraintHorizontal_bias="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_nick" app:layout_constraintWidth_max="-2" app:piv_noLevelColor="@color/color_666666 /* #FF666666 */">
      </com.kiyo.mobile.ui.widget.PrettyIDView>
      <ImageView android:id="@id/copy_id" android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/ic_id_copy" android:layout_marginStart="@dimen/dp_7" app:layout_constraintBottom_toBottomOf="@id/tv_ids" app:layout_constraintStart_toEndOf="@id/tv_ids" app:layout_constraintTop_toTopOf="@id/tv_ids">
      </ImageView>
      <LinearLayout android:gravity="0x10" android:orientation="0" android:id="@id/ll_base_info" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_13" android:layout_marginRight="@dimen/dp_15" android:layout_marginHorizontal="@dimen/dp_15" app:layout_constraintStart_toStartOf="@id/tv_nick" app:layout_constraintTop_toBottomOf="@id/tv_ids">
        <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_country" android:layout_width="@dimen/dp_26" android:layout_height="@dimen/dp_18" android:scaleType="1" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_8">
        </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
        <com.kiyo.mobile.ui.widget.UserSexView android:id="@id/iv_gender" android:layout_width="@dimen/dp_39" android:layout_height="@dimen/dp_18" android:layout_marginRight="@dimen/dp_8" android:contentDescription="@res/0x00000000" android:layout_marginEnd="@dimen/dp_8">
        </com.kiyo.mobile.ui.widget.UserSexView>
        <com.kiyo.mobile.ui.me.user.widget.LevelLabelsView android:id="@id/level_view" android:layout_width="-2" android:layout_height="-2" android:layout_marginRight="@dimen/dp_8" android:layout_marginEnd="@dimen/dp_8">
        </com.kiyo.mobile.ui.me.user.widget.LevelLabelsView>
        <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_broadcast_flag" android:visibility="2" android:layout_width="@dimen/dp_20" android:layout_height="@dimen/dp_20" android:layout_marginRight="@dimen/dp_8" android:src="@mipmap/ic_user_anchor_flag" android:scaleType="1" android:adjustViewBounds="true" android:layout_marginEnd="@dimen/dp_8">
        </androidx.appcompat.widget.AppCompatImageView>
        <HorizontalScrollView android:scrollbars="0x0" android:layout_width="0dp" android:layout_height="@dimen/dp_26" android:layout_weight="1" android:overScrollMode="2">
          <RelativeLayout android:descendantFocusability="2" android:layout_width="-1" android:layout_height="@dimen/dp_26" android:layoutDirection="0">
            <com.kiyo.mobile.ui.me.user.widget.WearBadgeView android:id="@id/rv_wear_badges" android:visibility="2" android:layout_width="-1" android:layout_height="-1" android:layoutDirection="3" android:nestedScrollingEnabled="false">
            </com.kiyo.mobile.ui.me.user.widget.WearBadgeView>
          </RelativeLayout>
        </HorizontalScrollView>
      </LinearLayout>
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="@color/color_ff8c8c8c /* #FF8C8C8C */" android:ellipsize="3" android:id="@id/tv_signature" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_16" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_16" android:maxLines="4" android:includeFontPadding="false" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintEnd_toEndOf="@id/dt_content" app:layout_constraintStart_toStartOf="@id/dt_content" app:layout_constraintTop_toBottomOf="@id/ll_base_info">
      </androidx.appcompat.widget.AppCompatTextView>
      <LinearLayout android:orientation="1" android:id="@id/gp_follow" android:paddingLeft="@dimen/dp_10" android:paddingRight="@dimen/dp_10" android:layout_width="0dp" android:layout_height="-2" android:layout_marginTop="@dimen/dp_20" android:layout_marginStart="@dimen/dp_16" android:paddingHorizontal="@dimen/dp_10" app:layout_constraintEnd_toStartOf="@id/gp_fans" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_signature">
        <TextView android:textSize="@dimen/dp_20" android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:gravity="0x11" android:id="@id/tv_follow_number" android:layout_width="-1" android:layout_height="-1" android:text="0" android:maxLines="1" android:textDirection="5">
        </TextView>
        <TextView android:textSize="@dimen/dp_12" android:textColor="@color/color_b3b3b3 /* #FFB3B3B3 */" android:gravity="0x11" android:id="@id/tv_follow_title" android:layout_width="-1" android:layout_height="-1" android:text="@string/room_my_follow /* "Follow" */" android:textDirection="5">
        </TextView>
      </LinearLayout>
      <LinearLayout android:orientation="1" android:id="@id/gp_fans" android:paddingLeft="@dimen/dp_10" android:paddingRight="@dimen/dp_10" android:layout_width="0dp" android:layout_height="-2" android:paddingHorizontal="@dimen/dp_10" app:layout_constraintEnd_toStartOf="@id/gp_visitor" app:layout_constraintStart_toEndOf="@id/gp_follow" app:layout_constraintTop_toTopOf="@id/gp_follow">
        <TextView android:textSize="@dimen/dp_20" android:textStyle="0x1" android:textColor="@colo
```

## res/layout/activity_user_invitation.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_user_invitation_0" android:layout_width="-1" android:layout_height="-1">
  <androidx.appcompat.widget.AppCompatImageView android:layout_width="-1" android:layout_height="-1" android:src="@mipmap/divide_into_bg" android:scaleType="1" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:hasRightTitle="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:rightTitle="@string/share_rule /* "Rule" */" app:title="@string/menu_my_recharge_share /* "Invitation" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.core.widget.NestedScrollView android:layout_width="-1" android:layout_height="0dp" android:fillViewport="true" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
    <LinearLayout android:orientation="1" android:layout_width="-1" android:layout_height="-1">
      <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_18" android:textStyle="0x1" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:layout_gravity="0x1" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="40dp" android:text="@string/divided_into_awards_tip /* "Inviting Friends to Register and Recharge" */" android:textDirection="5" android:paddingStart="@dimen/dp_10" android:paddingEnd="@dimen/dp_10">
      </androidx.appcompat.widget.AppCompatTextView>
      <LinearLayout android:orientation="1" android:background="@mipmap/invitation_bg" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_25" android:layout_marginTop="@dimen/dp_12" android:layout_marginRight="@dimen/dp_25" android:layout_marginHorizontal="@dimen/dp_25">
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textStyle="0x1" android:textColor="@color/color_ff2D3A47 /* #FF2D3A47 */" android:layout_gravity="0x1" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_30" android:text="@string/my_invitation_code /* "Your exclusive invitation code" */" android:textDirection="5">
        </androidx.appcompat.widget.AppCompatTextView>
        <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_20" android:textStyle="0x1" android:textColor="@color/color_ffff3a5e /* #FFFF3A5E */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/tv_my_invitation_code" android:paddingLeft="@dimen/dp_30" android:paddingTop="@dimen/dp_15" android:paddingRight="@dimen/dp_30" android:paddingBottom="@dimen/dp_15" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_13" android:drawablePadding="@dimen/dp_8" android:drawableEnd="@mipmap/ic_invitation_copy" android:textDirection="5" android:paddingHorizontal="@dimen/dp_30" android:paddingVertical="@dimen/dp_15" app:d_radius="@dimen/dp_5" app:drawableType="0" app:solidColor="@color/color_F6F6F6 /* #FFF6F6F6 */" app:strikeColor="#ffe6e8e9" app:strikeWidth="@dimen/dp_1">
        </com.juxiao.androidx.widget.DrawableTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_12" android:textColor="@color/common_color_9 /* #FF999999 */" android:gravity="0x11" android:layout_gravity="0x1" android:layout_width="-2" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_25" android:layout_marginTop="10dp" android:layout_marginRight="@dimen/dp_25" android:text="@string/invitation_code_user /* "(New friends may enter the invitation code within 3 days of register to bind with the inviter)" */" android:textDirection="5" android:layout_marginHorizontal="@dimen/dp_25">
        </androidx.appcompat.widget.AppCompatTextView>
        <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_15" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/invitation_fr" android:layout_width="@dimen/dp_230" android:layout_height="@dimen/dp_52" android:layout_marginTop="@dimen/dp_36" android:text="@string/invitation_fr /* "Invite friends" */" android:textDirection="5" app:angle="270" app:d_radius="@dimen/dp_4" app:drawableType="0" app:endColor="#ffff5e7f" app:startColor="#ffff98a2">
        </com.juxiao.androidx.widget.DrawableTextView>
        <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_15" android:textColor="@color/common_color_11 /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/input_invitation_code" android:layout_width="@dimen/dp_230" android:layout_height="@dimen/dp_52" android:layout_marginTop="@dimen/dp_10" android:text="@string/input_invitation_code /* "Enter Invitation Code" */" android:textAllCaps="false" android:textDirection="5" app:angle="270" app:d_radius="@dimen/dp_4" app:drawableType="0" app:endColor="#ffffa74d" app:startColor="#ffffe567">
        </com.juxiao.androidx.widget.DrawableTextView>
      </LinearLayout>
      <RelativeLayout android:id="@id/rl_bonus" android:background="@mipmap/invitation_bg3" android:paddingLeft="@dimen/dp_21" android:paddingRight="@dimen/dp_21" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_25" android:layout_marginTop="@dimen/dp_7" android:layout_marginRight="@dimen/dp_25" android:layout_marginHorizontal="@dimen/dp_25" android:paddingHorizontal="@dimen/dp_21">
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textColor="@color/color_ff2D3A47 /* #FF2D3A47 */" android:id="@id/accumulative_division_l" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="26dp" android:text="@string/accumulative_division /* "Accumulative Division" */" android:textDirection="5">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_12" android:textColor="@color/common_color_9 /* #FF999999 */" android:id="@id/today_invitation_num" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:layout_marginBottom="24dp" android:text="@string/divide_today /* "(Divided into %s gold coins today)" */" android:layout_below="@id/accumulative_division_l" android:textDirection="5">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_15" android:textColor="@color/color_ff2D3A47 /* #FF2D3A47 */" android:id="@id/invitation_num" android:layout_width="-2" android:layout_height="-2" android:layout_centerVertical="true" android:textDirection="5" android:layout_alignParentEnd="true">
        </androidx.appcompat.widget.AppCompatTextView>
        <ImageView android:layout_width="-2" android:layout_height="-2" android:src="@mipmap/ic_charge_item_gold" android:layout_centerVertical="true" android:textDirection="5" android:layout_marginEnd="@dimen/dp_8" android:layout_toStartOf="@id/invitation_num">
        </ImageView>
      </RelativeLayout>
      <RelativeLayout android:id="@id/rl_invitation" android:background="@mipmap/invitation_bg3" android:paddingLeft="@dimen/dp_21" android:paddingRight="@dimen/dp_21" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_25" android:layout_marginTop="7dp" android:layout_marginRight="@dimen/dp_25" android:layout_marginHorizontal="@dimen/dp_25" android:paddingHorizontal="@dimen/dp_21">
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_16" android:textColor="@color/color_ff2D3A47 /* #FF2D3A47 */" android:id="@id/invitation_p_l" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="26dp" android:text="@string/invitation_persons /* "Number of invited persons" */" android:textDirection="5">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_12" android:textColor="@color/common_color_9 /* #FF999999 */" android:id="@id/today_invitation_p" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="10dp" android:layout_marginBottom="24dp" android:text="@string/invitation_persons_today /* "(Today we have invited %s)" */" android:layout_below="@id/invitation_p_l" android:textDirection="5">
        </androidx.appcompat.widget.AppCompatTextView>
        <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_15" android:textColor="@color/color_ff2D3A47 /* #FF2D3A47 */" android:id="@id/invitation_p" android:layout_width="-2" android:layout_height="-2" android:layout_centerVertical="true" android:textDirection="5" android:layout_alignParentEnd="true">
        </androidx.appcompat.widget.AppCompatTextView>
      </RelativeLayout>
    </LinearLayout>
  </androidx.core.widget.NestedScrollView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_verify_login.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_verify_login_0" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" android:layout_width="-1" android:layout_height="-2" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:title="@string/verify_code_login /* "Verification code login" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_phone_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_110" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_national_flag" android:layout_width="@dimen/dp_27" android:layout_height="@dimen/dp_18" android:layout_centerVertical="true" android:contentDescription="@res/0x00000000" android:layout_marginStart="@dimen/dp_11" app:layout_constraintBottom_toBottomOf="@id/tv_phone_county_code" app:layout_constraintStart_toStartOf="@id/dt_phone_item" app:layout_constraintTop_toTopOf="@id/tv_phone_county_code">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x10" android:id="@id/tv_phone_county_code" android:layout_width="-2" android:layout_height="0dp" android:textDirection="5" android:paddingStart="@dimen/dp_7" android:paddingEnd="@dimen/dp_12" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/iv_national_flag" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <View android:id="@id/view_line" android:background="@color/color_ffcecece /* #FFCECECE */" android:layout_width="@dimen/dp_1" android:layout_height="@dimen/dp_10" android:layout_marginStart="@dimen/dp_5" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/tv_phone_county_code" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </View>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="14sp" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:id="@id/phone_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/input_phone /* "Please enter phone number" */" android:maxLines="1" android:maxLength="20" android:inputType="0x3" android:imeOptions="0x5" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_4" android:autofillHints="@string/input_phone /* "Please enter phone number" */" app:layout_constraintBottom_toBottomOf="@id/dt_phone_item" app:layout_constraintEnd_toEndOf="@id/dt_phone_item" app:layout_constraintStart_toEndOf="@id/view_line" app:layout_constraintTop_toTopOf="@id/dt_phone_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/dt_verify_item" android:layout_width="-1" android:layout_height="@dimen/dp_60" android:layout_marginLeft="@dimen/dp_33" android:layout_marginTop="@dimen/dp_18" android:layout_marginRight="@dimen/dp_33" android:layout_marginHorizontal="@dimen/dp_33" app:d_radius="@dimen/dp_30" app:drawableType="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/dt_phone_item" app:solidColor="@color/color_FFF9F9F9 /* #FFF9F9F9 */">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/dp_14" android:textColorHint="@color/color_A8A8A8 /* #FFA8A8A8 */" android:gravity="0x10" android:id="@id/code_edt" android:background="@res/0x00000000" android:layout_width="@dimen/dp_0" android:layout_height="@dimen/dp_0" android:hint="@string/please_input_verify_code /* "Please enter code" */" android:maxLines="1" android:singleLine="true" android:maxLength="6" android:digits="@string/edit_password_selectable /* "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=>,.>?/;:'" */" android:inputType="0x2" android:textDirection="5" android:layout_marginStart="@dimen/dp_20" android:layout_marginEnd="@dimen/dp_10" android:autofillHints="@string/please_input_verify_code /* "Please enter code" */" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toStartOf="@id/code_get_tv" app:layout_constraintStart_toStartOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatEditText>
  <com.juxiao.androidx.widget.DrawableTextView android:textColor="#ffa16c2f" android:gravity="0x11" android:id="@id/code_get_tv" android:layout_width="@dimen/dp_76" android:layout_height="@dimen/dp_32" android:minWidth="@dimen/dp_50" android:text="@string/send /* "Send" */" android:textDirection="5" android:layout_marginEnd="@dimen/dp_12" app:d_radius="@dimen/dp_16" app:drawableType="0" app:layout_constraintBottom_toBottomOf="@id/dt_verify_item" app:layout_constraintEnd_toEndOf="@id/dt_verify_item" app:layout_constraintTop_toTopOf="@id/dt_verify_item" app:solidColor="#ffffefd3">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_A8A8A8 /* #FFA8A8A8 */" android:gravity="0x11" android:layout_gravity="0x800005" android:id="@id/pwd_tv" android:padding="@dimen/dp_6" android:visibility="2" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_10" android:text="@string/psw_login /* "Password login" */" android:layout_marginStart="@dimen/dp_10" app:layout_constraintStart_toStartOf="@id/dt_verify_item" app:layout_constraintTop_toBottomOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:textColor="@color/color_333333 /* #FF333333 */" android:gravity="0x11" android:id="@id/contact_us_tv" android:layout_width="-2" android:layout_height="@dimen/dp_30" android:layout_marginTop="@dimen/dp_10" android:text="@string/wallet_call_us /* "Contact us" */" android:layout_marginEnd="@dimen/dp_10" app:layout_constraintEnd_toEndOf="@id/dt_verify_item" app:layout_constraintTop_toBottomOf="@id/dt_verify_item">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:enabled="false" android:textSize="@dimen/dp_18" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x1" android:id="@id/next_btn" android:background="@drawable/bg_login_next" android:layout_width="0dp" android:layout_height="@dimen/dp_48" android:layout_marginLeft="@dimen/dp_57" android:layout_marginRight="@dimen/dp_57" android:layout_marginBottom="@dimen/dp_175" android:text="@string/login /* "Log in" */" android:layout_marginHorizontal="@dimen/dp_57" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintWidth_max="@dimen/dp_260">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_video_rank_list.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:orientation="1" android:layout_width="-1" android:layout_height="-1">
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/color_b160f6 /* #FFB160F6 */" app:leftImgRes="@drawable/arrow_left_white" app:title="@string/gift_rank_contribution /* "Gift Contribution" */" app:titleColor="@color/white /* #FFFFFFFF */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator android:id="@id/indicator" android:background="@color/color_b160f6 /* #FFB160F6 */" android:layout_width="-1" android:layout_height="@dimen/dp_50">
  </com.kiyo.mobile.ui.widget.magicindicator.MagicIndicator>
  <com.kiyo.mobile.ui.widget.RtlViewPagerFixed android:id="@id/viewpager" android:layout_width="-1" android:layout_height="-1" android:overScrollMode="2" app:layout_behavior="@string/appbar_scrolling_view_behavior /* "com.google.android.material.appbar.AppBarLayout$ScrollingViewBehavior" */">
  </com.kiyo.mobile.ui.widget.RtlViewPagerFixed>
</LinearLayout>
```

## res/layout/activity_video_room_master_finished.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_video_room_master_finished_0" android:layout_width="-1" android:layout_height="-1">
  <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/avatar_iv" android:layout_width="-1" android:layout_height="-1" android:scaleType="6" android:contentDescription="@res/0x00000000">
  </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
  <androidx.appcompat.widget.AppCompatImageView android:background="@color/black_transparent_80 /* #CD000000 */" android:layout_width="-1" android:layout_height="-1" android:contentDescription="@res/0x00000000">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_36" android:textStyle="0x1" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_title" android:layout_width="-1" android:layout_height="-2" android:text="@string/finish_live /* "Finish" */" app:layout_constraintBottom_toTopOf="@id/tv_content" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:background="@color/white /* #FFFFFFFF */" android:layout_width="@dimen/dp_48" android:layout_height="@dimen/dp_1" android:contentDescription="@res/0x00000000" app:layout_constraintBottom_toBottomOf="@id/tv_content" app:layout_constraintEnd_toStartOf="@id/tv_content" app:layout_constraintTop_toTopOf="@id/tv_content">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/text_size_18" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_content" android:padding="@dimen/dp_10" android:layout_width="-2" android:layout_height="-2" android:text="@string/live_stream_achievements /* "Live Achievements" */" app:layout_constraintBottom_toTopOf="@id/live_time_tv" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatImageView android:background="@color/white /* #FFFFFFFF */" android:layout_width="@dimen/dp_48" android:layout_height="@dimen/dp_1" android:contentDescription="@res/0x00000000" app:layout_constraintBottom_toBottomOf="@id/tv_content" app:layout_constraintStart_toEndOf="@id/tv_content" app:layout_constraintTop_toTopOf="@id/tv_content">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/live_time_tv" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_50" android:layout_marginStart="@dimen/dp_30" app:layout_constraintBottom_toTopOf="@id/live_time_tv_title" app:layout_constraintEnd_toStartOf="@id/earnings_tv" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_content">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/live_time_tv_title" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_2" android:text="@string/live_duration /* "Live Time" */" app:layout_constraintBottom_toTopOf="@id/beholder_tv" app:layout_constraintEnd_toEndOf="@id/live_time_tv" app:layout_constraintStart_toStartOf="@id/live_time_tv" app:layout_constraintTop_toBottomOf="@id/live_time_tv">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/earnings_tv" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_50" android:layout_marginEnd="@dimen/dp_30" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toEndOf="@id/live_time_tv" app:layout_constraintTop_toBottomOf="@id/tv_content">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="@color/color_999999 /* #FF999999 */" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_2" android:text="@string/home_gain /* "Live Income" */" app:layout_constraintEnd_toEndOf="@id/earnings_tv" app:layout_constraintStart_toStartOf="@id/earnings_tv" app:layout_constraintTop_toBottomOf="@id/earnings_tv">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/beholder_tv" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_50" android:layout_marginStart="@dimen/dp_30" app:layout_constraintBottom_toTopOf="@id/beholder_tv_title" app:layout_constraintEnd_toStartOf="@id/add_fans_tv" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/live_time_tv_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="@color/color_999999 /* #FF999999 */" android:id="@id/beholder_tv_title" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_2" android:text="@string/viewers /* "Live Audience" */" app:layout_constraintBottom_toTopOf="@id/exit_btn" app:layout_constraintEnd_toEndOf="@id/beholder_tv" app:layout_constraintStart_toStartOf="@id/beholder_tv" app:layout_constraintTop_toBottomOf="@id/beholder_tv">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_17" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/add_fans_tv" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:layout_marginTop="@dimen/dp_50" android:layout_marginEnd="@dimen/dp_30" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_weight="1" app:layout_constraintStart_toEndOf="@id/beholder_tv" app:layout_constraintTop_toBottomOf="@id/live_time_tv_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_13" android:textColor="@color/color_999999 /* #FF999999 */" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_2" android:text="@string/new_fans_in_field /* "New Fans" */" app:layout_constraintEnd_toEndOf="@id/add_fans_tv" app:layout_constraintStart_toStartOf="@id/add_fans_tv" app:layout_constraintTop_toBottomOf="@id/add_fans_tv">
  </androidx.appcompat.widget.AppCompatTextView>
  <com.juxiao.androidx.widget.DrawableTextView android:textSize="15sp" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/exit_btn" android:layout_width="@dimen/dp_220" android:layout_height="@dimen/dp_45" android:layout_marginTop="@dimen/dp_50" android:text="@string/back_to_homepage /* "Back to home" */" android:textAllCaps="false" app:angle="270" app:d_radius="@dimen/dp_25" app:drawableType="0" app:endColor="@color/color_FFE99A29 /* #FFE99A29 */" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/beholder_tv_title" app:startColor="@color/color_FFFFC876 /* #FFFFC876 */">
  </com.juxiao.androidx.widget.DrawableTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_wallet_normal.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:tag="layout/activity_wallet_normal_0" android:background="@color/color_FFF9F8F4 /* #FFF9F8F4 */" android:layout_width="-1" android:layout_height="-1">
  <androidx.appcompat.widget.AppCompatImageView android:layout_width="-1" android:layout_height="-2" android:src="@mipmap/bg_fragment_me" android:scaleType="6" app:layout_constraintTop_toTopOf="0">
  </androidx.appcompat.widget.AppCompatImageView>
  <com.juxiao.androidx.widget.AppToolBar android:id="@id/toolbar" app:barBackColor="@color/transparent /* #00000000 */" app:hasRightTitle="true" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0" app:rightTitle="@string/bill_title /* "Bill" */" app:rightTitleColor="@color/color_A8A8A8 /* #FFA8A8A8 */" app:title="@string/menu_my_wallet /* "My Wallet" */" style="@style/AppToolBar_style">
  </com.juxiao.androidx.widget.AppToolBar>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/iv_recharge_bg" android:layout_width="-1" android:layout_height="-2" android:layout_marginLeft="@dimen/dp_16" android:layout_marginTop="@dimen/dp_15" android:layout_marginRight="@dimen/dp_16" android:src="@mipmap/ic_charge_title_bg" android:adjustViewBounds="true" android:contentDescription="@res/0x00000000" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintBottom_toTopOf="@id/tv_recharge" app:layout_constraintDimensionRatio="333:159" app:layout_constraintEnd_toEndOf="0" app:layout_constraintHorizontal_bias="0.368" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/toolbar">
  </androidx.appcompat.widget.AppCompatImageView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textColor="@color/color_FFBC7F30 /* #FFBC7F30 */" android:id="@id/tv_diamond_title" android:layout_width="-2" android:layout_height="-2" android:layout_marginBottom="@dimen/dp_18" android:text="@string/gold /* "Gold" */" android:includeFontPadding="false" android:layout_marginStart="@dimen/dp_22" app:layout_constraintBottom_toTopOf="@id/tv_diamond_count" app:layout_constraintStart_toStartOf="@id/iv_recharge_bg" app:layout_constraintTop_toBottomOf="@id/toolbar" app:layout_constraintTop_toTopOf="@id/iv_recharge_bg" app:layout_constraintVertical_chainStyle="2">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_32" android:textStyle="0x1" android:textColor="@color/white /* #FFFFFFFF */" android:id="@id/tv_diamond_count" android:layout_width="-2" android:layout_height="-2" android:includeFontPadding="false" android:drawablePadding="@dimen/dp_12" android:textDirection="5" android:textAlignment="5" android:layout_marginStart="@dimen/dp_22" app:drawableEndCompat="@mipmap/ic_charge_item_gold" app:layout_constraintBottom_toBottomOf="@id/iv_recharge_bg" app:layout_constraintStart_toStartOf="@id/iv_recharge_bg" app:layout_constraintTop_toBottomOf="@id/tv_diamond_title">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_16" android:textStyle="0x1" android:textColor="@color/color_333333 /* #FF333333 */" android:id="@id/tv_recharge" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_15" android:text="@string/charge /* "Recharge" */" android:layout_marginStart="@dimen/dp_20" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/iv_recharge_bg">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.recyclerview.widget.RecyclerView android:id="@id/rv_list" android:layout_width="-1" android:layout_height="@dimen/dp_0" android:layout_marginLeft="@dimen/dp_16" android:layout_marginTop="@dimen/dp_16" android:layout_marginRight="@dimen/dp_16" android:layout_marginBottom="@dimen/dp_16" android:layout_marginHorizontal="@dimen/dp_16" app:layout_constraintBottom_toTopOf="@id/tv_h5_pay" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toBottomOf="@id/tv_recharge">
  </androidx.recyclerview.widget.RecyclerView>
  <com.juxiao.androidx.widget.DrawableTextView android:id="@id/tv_h5_pay" android:layout_width="-1" android:layout_height="@dimen/dp_42" android:layout_marginLeft="@dimen/dp_12" android:layout_marginRight="@dimen/dp_12" android:layout_marginBottom="@dimen/dp_34" android:layout_marginHorizontal="@dimen/dp_12" app:d_radius="@dimen/dp_26" app:drawableType="0" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintStart_toStartOf="0" app:solidColor="#ffffefd3">
  </com.juxiao.androidx.widget.DrawableTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_FFA16C2F /* #FFA16C2F */" android:ellipsize="4" android:id="@id/tv_recharge_tip" android:focusable="true" android:focusableInTouchMode="true" android:layout_width="@dimen/dp_0" android:layout_height="-2" android:text="@string/any_question_about_recharge /* "Any question about recharge?" */" android:singleLine="true" android:marqueeRepeatLimit="-1" android:textDirection="5" android:layout_marginStart="@dimen/dp_23" android:layout_marginEnd="@dimen/dp_40" app:layout_constraintBottom_toBottomOf="@id/tv_h5_pay" app:layout_constraintEnd_toStartOf="@id/tv_feedback" app:layout_constraintStart_toStartOf="@id/tv_h5_pay" app:layout_constraintTop_toTopOf="@id/tv_h5_pay">
  </androidx.appcompat.widget.AppCompatTextView>
  <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_FFC69D78 /* #FFC69D78 */" android:gravity="0x11" android:id="@id/tv_feedback" android:layout_width="-2" android:layout_height="@dimen/dp_42" android:text="@string/setting_feedback /* "Feedback" */" android:includeFontPadding="false" android:drawablePadding="@dimen/dp_7" android:drawableEnd="@mipmap/ic_wallet_feedback_next" android:textDirection="5" android:layout_marginEnd="@dimen/dp_17" android:drawableTint="@color/color_FFC69D78 /* #FFC69D78 */" app:layout_constraintBottom_toBottomOf="@id/tv_h5_pay" app:layout_constraintEnd_toEndOf="@id/tv_h5_pay" app:layout_constraintTop_toTopOf="@id/tv_h5_pay">
  </androidx.appcompat.widget.AppCompatTextView>
</androidx.constraintlayout.widget.ConstraintLayout>
```

## res/layout/activity_watch_live_list_item_over.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.appcompat.widget.AppCompatTextView xmlns:android="http://schemas.android.com/apk/res/android" android:textSize="@dimen/dp_12" android:textColor="@color/color_CCCCCC /* #FFCCCCCC */" android:gravity="0x1" android:paddingLeft="@dimen/dp_15" android:paddingTop="@dimen/dp_16" android:paddingRight="@dimen/dp_15" android:paddingBottom="@dimen/dp_16" android:layout_width="-1" android:layout_height="-2" android:text="@string/only_show_three_month_history /* "—Only show the records of the last three months—" */" android:textDirection="5" android:paddingHorizontal="@dimen/dp_15" android:paddingVertical="@dimen/dp_16">
</androidx.appcompat.widget.AppCompatTextView>
```

## res/layout/activity_watch_live_list_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="-1" android:layout_height="@dimen/dp_76" android:layout_marginLeft="@dimen/dp_15" android:layout_marginTop="@dimen/dp_8" android:layout_marginRight="@dimen/dp_15" android:layout_marginBottom="@dimen/dp_8" android:layout_marginHorizontal="@dimen/dp_15" android:layout_marginVertical="@dimen/dp_8" app:cardCornerRadius="@dimen/dp_8" app:cardElevation="@dimen/dp_4">
  <androidx.constraintlayout.widget.ConstraintLayout android:layout_width="-1" android:layout_height="-1">
    <com.tongdaxing.erban.libcommon.widget.image.RecycledImageView android:id="@id/iv_avatar" android:layout_width="@dimen/dp_48" android:layout_height="@dimen/dp_48" android:layout_marginStart="@dimen/dp_14" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toStartOf="0" app:layout_constraintTop_toTopOf="0">
    </com.tongdaxing.erban.libcommon.widget.image.RecycledImageView>
    <com.kiyo.mobile.ui.home.widget.DynamicView android:id="@id/dv_onLive" android:visibility="2" android:layout_width="-2" android:layout_height="@dimen/dp_14" app:dynamic_background_resource="@drawable/shape_rank_online_item" app:dynamic_text_color="@color/color_bt_text /* #FFB96A1B */" app:layout_constraintBottom_toBottomOf="@id/iv_avatar" app:layout_constraintEnd_toEndOf="@id/iv_avatar" app:layout_constraintStart_toStartOf="@id/iv_avatar">
    </com.kiyo.mobile.ui.home.widget.DynamicView>
    <androidx.appcompat.widget.AppCompatTextView android:textColor="@color/color_333333 /* #FF333333 */" android:ellipsize="3" android:id="@id/tv_nick" android:layout_width="-2" android:layout_height="-2" android:maxWidth="@dimen/dp_120" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_10" app:layout_constraintBottom_toTopOf="@id/tv_signature" app:layout_constraintStart_toEndOf="@id/iv_avatar" app:layout_constraintTop_toTopOf="0" app:layout_constraintVertical_chainStyle="2">
    </androidx.appcompat.widget.AppCompatTextView>
    <androidx.appcompat.widget.AppCompatTextView android:textSize="@dimen/dp_11" android:ellipsize="3" android:id="@id/tv_signature" android:layout_width="-2" android:layout_height="-2" android:layout_marginTop="@dimen/dp_3" android:maxWidth="@dimen/dp_180" android:lines="1" android:includeFontPadding="false" android:textDirection="5" android:layout_marginStart="@dimen/dp_10" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintStart_toEndOf="@id/iv_avatar" app:layout_constraintTop_toBottomOf="@id/tv_nick">
    </androidx.appcompat.widget.AppCompatTextView>
    <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/dp_12" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:id="@id/tv_follow" android:paddingLeft="@dimen/dp_13" android:paddingRight="@dimen/dp_13" android:visibility="2" android:layout_width="-2" android:layout_height="@dimen/dp_25" android:minWidth="@dimen/dp_60" android:text="@string/main_attention /* "Follow" */" android:includeFontPadding="false" android:textDirection="5" android:layout_marginEnd="@dimen/dp_14" android:paddingHorizontal="@dimen/dp_13" app:d_radius="@dimen/dp_13" app:drawableType="0" app:endColor="@color/color_FFE99A29 /* #FFE99A29 */" app:layout_constraintBottom_toBottomOf="0" app:layout_constraintEnd_toEndOf="0" app:layout_constraintTop_toTopOf="0" app:startColor="@color/color_FFFFC876 /* #FFFFC876 */">
    </com.juxiao.androidx.widget.DrawableTextView>
  </androidx.constraintlayout.widget.ConstraintLayout>
</androidx.cardview.widget.CardView>
```

## res/layout/com_accountkit_activity_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<merge xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto">
  <com.facebook.accountkit.ui.AspectFrameLayout android:id="@id/com_accountkit_background" android:layout_width="-1" android:layout_height="-1">
  </com.facebook.accountkit.ui.AspectFrameLayout>
  <RelativeLayout android:layout_width="-1" android:layout_height="-1">
    <FrameLayout android:id="@id/com_accountkit_content_bottom_keyboard_fragment" android:layout_alignParentBottom="true" style="@style/AccountKit.FragmentContainer">
    </FrameLayout>
    <ScrollView android:id="@id/com_accountkit_scroll_view" android:layout_width="-1" android:layout_height="-1" android:layout_above="@id/com_accountkit_content_bottom_keyboard_fragment" android:layout_alignParentTop="true">
      <com.facebook.accountkit.ui.ConstrainedLinearLayout android:orientation="1" android:id="@id/com_accountkit_content_view" android:layout_width="-1" android:layout_height="-2" app:com_accountkit_min_height="?attr/com_accountkit_content_min_height">
        <FrameLayout android:id="@id/com_accountkit_header_fragment" android:layout_weight="?attr/com_accountkit_content_header_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_content_top_fragment" android:layout_weight="?attr/com_accountkit_content_top_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_content_top_text_fragment" android:layout_weight="?attr/com_accountkit_content_text_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_content_center_fragment" android:layout_weight="?attr/com_accountkit_content_body_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_content_bottom_text_fragment" android:layout_weight="?attr/com_accountkit_content_text_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_content_bottom_fragment" android:layout_weight="?attr/com_accountkit_content_bottom_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
        <FrameLayout android:id="@id/com_accountkit_footer_fragment" android:layout_weight="?attr/com_accountkit_content_footer_layout_weight" style="@style/AccountKit.FragmentContainer">
        </FrameLayout>
      </com.facebook.accountkit.ui.ConstrainedLinearLayout>
    </ScrollView>
  </RelativeLayout>
</merge>
```

## res/layout/com_facebook_activity_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" android:id="@id/com_facebook_fragment_container" android:layout_width="-1" android:layout_height="-1">
</FrameLayout>
```

## res/layout/crop__activity_crop.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="-1" android:layout_height="-1">
  <com.soundcloud.android.crop.CropImageView android:id="@id/crop_image" android:background="@drawable/crop__texture" android:layout_width="-1" android:layout_height="-1" android:layout_above="@id/done_cancel_bar" android:layout_alignParentTop="true">
  </com.soundcloud.android.crop.CropImageView>
  <include android:id="@id/done_cancel_bar" android:layout_width="-1" android:layout_height="50dp" android:layout_alignParentBottom="true" layout="@layout/crop__layout_done_cancel">
  </include>
</RelativeLayout>
```

## res/layout/nim_message_activity_actions_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="1" android:id="@id/actionsLayout" android:background="@color/white /* #FFFFFFFF */" android:visibility="2" android:layout_width="-1" android:layout_height="-2">
  <androidx.viewpager.widget.ViewPager android:id="@id/viewPager" android:layout_width="-1" android:layout_height="@dimen/message_bottom_function_viewpager_height" android:layout_marginTop="4dp" android:layout_marginBottom="8dp">
  </androidx.viewpager.widget.ViewPager>
  <LinearLayout android:gravity="0x11" android:orientation="0" android:id="@id/actions_page_indicator" android:layout_width="-1" android:layout_height="8dp" android:layout_marginBottom="4dp">
  </LinearLayout>
</LinearLayout>
```

## res/layout/nim_message_activity_bottom_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="1" android:id="@id/messageActivityBottomLayout" android:layout_width="-1" android:layout_height="-2">
  <include layout="@layout/nim_message_activity_text_layout">
  </include>
  <com.netease.nim.uikit.session.emoji.EmoticonPickerView android:id="@id/emoticon_picker_view" android:visibility="2" android:layout_width="-2" android:layout_height="-2">
  </com.netease.nim.uikit.session.emoji.EmoticonPickerView>
</LinearLayout>
```

## res/layout/nim_message_activity_text_layout.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:id="@id/textMessageLayout" android:background="@drawable/nim_message_view_bottom" android:paddingTop="@dimen/bottom_component_margin_horizontal" android:paddingBottom="@dimen/bottom_component_margin_horizontal" android:layout_width="-1" android:layout_height="-2" android:paddingVertical="@dimen/bottom_component_margin_horizontal">
  <FrameLayout android:id="@id/switchLayout" android:layout_width="-2" android:layout_height="-2" android:layout_centerVertical="true" android:layout_marginStart="@dimen/dp_10" android:layout_marginEnd="@dimen/dp_6">
    <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x11" android:id="@id/buttonAudioMessage" android:background="@drawable/nim_message_button_bottom_audio" android:layout_width="-2" android:layout_height="-2" android:scaleType="5" android:contentDescription="@string/empty">
    </androidx.appcompat.widget.AppCompatImageView>
    <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x11" android:id="@id/buttonTextMessage" android:background="@drawable/nim_message_button_bottom_text_selector" android:layout_width="-2" android:layout_height="-2" android:scaleType="5" android:contentDescription="@string/empty">
    </androidx.appcompat.widget.AppCompatImageView>
  </FrameLayout>
  <androidx.appcompat.widget.AppCompatButton android:textSize="@dimen/text_size_15" android:textColor="#ffcecece" android:gravity="0x11" android:id="@id/audioRecord" android:background="@drawable/nim_msg_input_bg" android:visibility="1" android:layout_width="-1" android:layout_height="35dp" android:text="@string/record_audio /* "Hold to talk" */" android:textAllCaps="false" android:layout_marginEnd="@dimen/bottom_component_margin_horizontal" android:layout_toStartOf="@id/emoji_button" android:layout_toEndOf="@id/switchLayout" style="?attr/0x0101032b">
  </androidx.appcompat.widget.AppCompatButton>
  <androidx.appcompat.widget.AppCompatEditText android:textSize="@dimen/text_size_13" android:textColor="#ff333333" android:id="@id/editTextMessage" android:background="@drawable/nim_msg_input_bg" android:paddingLeft="@dimen/dp_10" android:paddingTop="2dp" android:paddingRight="@dimen/dp_10" android:paddingBottom="2dp" android:layout_width="-1" android:layout_height="@dimen/dp_36" android:maxHeight="@dimen/dp_72" android:hint="@string/room_input_speak /* "Enter what you want to say here…" */" android:maxLines="4" android:inputType="0x20001" android:textDirection="5" android:textAlignment="5" android:layout_marginEnd="@dimen/dp_6" android:layout_toStartOf="@id/emoji_button" android:layout_toEndOf="@id/switchLayout" android:paddingHorizontal="@dimen/dp_10" android:paddingVertical="2dp" android:autofillHints="@string/room_input_speak /* "Enter what you want to say here…" */">
  </androidx.appcompat.widget.AppCompatEditText>
  <View android:id="@id/editTextMessage_disable" android:paddingLeft="@dimen/dp_10" android:paddingTop="2dp" android:paddingRight="@dimen/dp_10" android:paddingBottom="2dp" android:visibility="2" android:layout_width="-1" android:layout_height="@dimen/dp_36" android:maxHeight="@dimen/dp_72" android:layout_marginEnd="@dimen/dp_6" android:layout_toStartOf="@id/emoji_button" android:layout_toEndOf="@id/switchLayout" android:paddingHorizontal="@dimen/dp_10" android:paddingVertical="2dp">
  </View>
  <androidx.appcompat.widget.AppCompatImageView android:id="@id/emoji_button" android:background="@drawable/nim_message_button_bottom_emoji_selector" android:layout_width="-2" android:layout_height="-2" android:scaleType="5" android:layout_alignBottom="@id/audioRecord" android:layout_centerVertical="true" android:contentDescription="@string/empty" android:layout_marginEnd="@dimen/dp_6" android:layout_toStartOf="@id/sendLayout">
  </androidx.appcompat.widget.AppCompatImageView>
  <FrameLayout android:id="@id/sendLayout" android:layout_width="-2" android:layout_height="-2" android:layout_centerVertical="true" android:layout_marginEnd="@dimen/dp_10" android:layout_alignParentEnd="true">
    <androidx.appcompat.widget.AppCompatImageView android:layout_gravity="0x11" android:id="@id/buttonMoreFuntionInText" android:background="@drawable/nim_message_button_bottom_add_selector" android:layout_width="-2" android:layout_height="-2" android:scaleType="5" android:contentDescription="@string/empty">
    </androidx.appcompat.widget.AppCompatImageView>
    <com.juxiao.androidx.widget.DrawableTextView android:textSize="@dimen/text_size_13" android:textColor="@color/white /* #FFFFFFFF */" android:gravity="0x11" android:layout_gravity="0x11" android:id="@id/buttonSendMessage" android:layout_width="42dp" android:layout_height="@dimen/dp_25" android:text="@string/send /* "Send" */" android:textDirection="5" app:d_radius="@dimen/dp_5" app:drawableType="0" app:endColor="@color/color_FFE99A29 /* #FFE99A29 */" app:startColor="@color/color_FFFFC876 /* #FFFFC876 */">
    </com.juxiao.androidx.widget.DrawableTextView>
  </FrameLayout>
</RelativeLayout>
```

## res/layout/ps_activity_container.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android" android:id="@id/support_container" android:fitsSystemWindows="true" android:layout_width="-1" android:layout_height="-1">
  <FrameLayout android:id="@id/fragment_container" android:layout_width="-1" android:layout_height="-1">
  </FrameLayout>
</RelativeLayout>
```

## res/layout/com_accountkit_fragment_confirmation_code_bottom.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="1" android:layout_width="-1" android:layout_height="-2">
  <com.facebook.accountkit.ui.ConstrainedLinearLayout style="@style/AccountKit.Container">
    <Button android:enabled="false" android:id="@id/com_accountkit_next_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_button_continue /* "Continue" */" style="@style/AccountKit.Button">
    </Button>
    <Space android:id="@id/com_accountkit_space" android:layout_width="-1" android:layout_height="@dimen/com_accountkit_space_medium">
    </Space>
    <TextView android:textColor="?attr/com_accountkit_text_color" android:gravity="0x1" android:id="@id/com_accountkit_retry_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_confirmation_code_text /* "I didn't get a code" */" style="@style/AccountKit.TitleText">
    </TextView>
    <Space android:layout_width="-1" android:layout_height="@dimen/com_accountkit_space_medium">
    </Space>
    <TextView android:gravity="0x1" android:id="@id/com_accountkit_confirmation_code_agreement" android:layout_width="-1" android:layout_height="-2" android:layout_marginTop="0dp" android:layout_marginBottom="0dp" android:text="@string/com_accountkit_confirmation_code_agreement" style="@style/AccountKit.AgreementText">
    </TextView>
  </com.facebook.accountkit.ui.ConstrainedLinearLayout>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_confirmation_code_center.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<Space xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="-1" android:layout_height="@dimen/com_accountkit_vertical_spacer_large_height">
</Space>
```

## res/layout/com_accountkit_fragment_confirmation_code_top.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="0" android:layout_marginTop="20dp" android:layout_marginBottom="5dp" android:layoutDirection="0" style="@style/AccountKit.Container">
  <include android:id="@id/com_accountkit_confirmation_code_1" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
  <Space android:layout_width="4dp" android:layout_height="-1">
  </Space>
  <include android:id="@id/com_accountkit_confirmation_code_2" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
  <Space android:layout_width="4dp" android:layout_height="-1">
  </Space>
  <include android:id="@id/com_accountkit_confirmation_code_3" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
  <Space android:layout_width="4dp" android:layout_height="-1">
  </Space>
  <include android:id="@id/com_accountkit_confirmation_code_4" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
  <Space android:layout_width="4dp" android:layout_height="-1">
  </Space>
  <include android:id="@id/com_accountkit_confirmation_code_5" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
  <Space android:layout_width="4dp" android:layout_height="-1">
  </Space>
  <include android:id="@id/com_accountkit_confirmation_code_6" layout="@layout/com_accountkit_confirmation_code_input">
  </include>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_email_login_bottom.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" style="@style/AccountKit.Container">
  <Button android:enabled="false" android:id="@id/com_accountkit_next_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_button_next /* "Next" */" style="@style/AccountKit.Button">
  </Button>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_email_login_center.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<Space xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="-1" android:layout_height="@dimen/com_accountkit_vertical_spacer_large_height">
</Space>
```

## res/layout/com_accountkit_fragment_email_login_text.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" style="@style/AccountKit.Container">
  <TextView android:gravity="0x1" android:id="@id/com_accountkit_text" android:layout_width="-1" android:layout_height="-2" style="@style/AccountKit.AgreementText">
  </TextView>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_email_login_top.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:layout_marginTop="20dp" android:layout_marginBottom="20dp" style="@style/AccountKit.Container">
  <com.facebook.accountkit.ui.ClearBackgroundTextInputLayout android:id="@id/com_accountkit_email_layout" android:layout_width="-1" android:layout_height="-2">
    <AutoCompleteTextView android:id="@id/com_accountkit_email" android:layout_width="-1" android:layout_height="-2" android:maxLines="1" android:ems="10" android:maxLength="254" android:inputType="0x21" android:imeOptions="0x5" style="@style/AccountKit.InputText">
    </AutoCompleteTextView>
  </com.facebook.accountkit.ui.ClearBackgroundTextInputLayout>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_email_verify_bottom.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:layout_marginTop="50dp" style="@style/AccountKit.Container">
  <Button android:enabled="true" android:id="@id/com_accountkit_check_email_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_check_email /* "Open your Email" */" style="@style/AccountKit.Button">
  </Button>
  <Space android:layout_width="-1" android:layout_height="24dp">
  </Space>
  <TextView android:textColor="?attr/com_accountkit_button_border_color" android:gravity="0x1" android:id="@id/com_accountkit_retry_email_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_email_not_received /* "Resend Email" */" style="@style/AccountKit.Text">
  </TextView>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_email_verify_center.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" android:paddingTop="5dp" android:paddingBottom="45dp" style="@style/AccountKit.IconContainer">
  <ImageView android:layout_gravity="0x1" android:id="@id/com_accountkit_icon_view" android:layout_width="85dp" android:layout_height="85dp" app:srcCompat="@drawable/com_accountkit_email">
  </ImageView>
</FrameLayout>
```

## res/layout/com_accountkit_fragment_error_bottom.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" style="@style/AccountKit.Container">
  <Button android:id="@id/com_accountkit_start_over_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_button_start_over /* "Try Again" */" style="@style/AccountKit.Button">
  </Button>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_error_center.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" style="@style/AccountKit.IconContainer">
  <ImageView android:layout_gravity="0x1" android:id="@id/com_accountkit_icon_view" android:layout_width="85dp" android:layout_height="85dp" app:srcCompat="@drawable/com_accountkit_error">
  </ImageView>
</FrameLayout>
```

## res/layout/com_accountkit_fragment_phone_login_bottom.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<com.facebook.accountkit.ui.ConstrainedLinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="1" style="@style/AccountKit.Container">
  <com.facebook.accountkit.ui.WhatsAppButton android:enabled="false" android:id="@id/com_accountkit_use_whatsapp_button" android:visibility="2" android:layout_width="-1" android:layout_height="-2" android:layout_marginBottom="@dimen/com_accountkit_vertical_spacer_small_height" android:text="@string/com_accountkit_button_use_whatsapp_icon /* "Use ◯" */" style="@style/AccountKit.Button">
  </com.facebook.accountkit.ui.WhatsAppButton>
  <Button android:enabled="false" android:id="@id/com_accountkit_next_button" android:layout_width="-1" android:layout_height="-2" android:text="@string/com_accountkit_button_next /* "Next" */" style="@style/AccountKit.Button">
  </Button>
  <TextView android:gravity="0x1" android:id="@id/com_accountkit_text" android:paddingTop="@dimen/com_accountkit_space_medium" android:visibility="2" android:layout_width="-1" android:layout_height="-2" style="@style/AccountKit.AgreementText">
  </TextView>
</com.facebook.accountkit.ui.ConstrainedLinearLayout>
```

## res/layout/com_accountkit_fragment_phone_login_center.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Decoded locally from Binary AXML -->
<Space xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="-1" android:layout_height="@dimen/com_accountkit_vertical_spacer_large_height">
</Space>
```

## res/values/dimens.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <dimen name="abc_action_bar_content_inset_material">16dp</dimen>
  <dimen name="abc_action_bar_content_inset_with_nav">72dp</dimen>
  <dimen name="abc_action_bar_default_height_material">56dp</dimen>
  <dimen name="abc_action_bar_default_padding_end_material">0dp</dimen>
  <dimen name="abc_action_bar_default_padding_start_material">0dp</dimen>
  <dimen name="abc_action_bar_elevation_material">4dp</dimen>
  <dimen name="abc_action_bar_icon_vertical_padding_material">16dp</dimen>
  <dimen name="abc_action_bar_overflow_padding_end_material">10dp</dimen>
  <dimen name="abc_action_bar_overflow_padding_start_material">6dp</dimen>
  <dimen name="abc_action_bar_stacked_max_height">48dp</dimen>
  <dimen name="abc_action_bar_stacked_tab_max_width">180dp</dimen>
  <dimen name="abc_action_bar_subtitle_bottom_margin_material">5dp</dimen>
  <dimen name="abc_action_bar_subtitle_top_margin_material">-3dp</dimen>
  <dimen name="abc_action_button_min_height_material">48dp</dimen>
  <dimen name="abc_action_button_min_width_material">48dp</dimen>
  <dimen name="abc_action_button_min_width_overflow_material">36dp</dimen>
  <dimen name="abc_alert_dialog_button_bar_height">48dp</dimen>
  <dimen name="abc_alert_dialog_button_dimen">48dp</dimen>
  <dimen name="abc_button_inset_vertical_material">6dp</dimen>
  <dimen name="abc_button_padding_horizontal_material">8dp</dimen>
  <dimen name="abc_cascading_menus_min_smallest_width">720dp</dimen>
  <dimen name="abc_config_prefDialogWidth">320dp</dimen>
  <dimen name="abc_control_corner_material">2dp</dimen>
  <dimen name="abc_control_inset_material">4dp</dimen>
  <dimen name="abc_control_padding_material">4dp</dimen>
  <dimen name="abc_dialog_corner_radius_material">2dp</dimen>
  <dimen name="abc_dialog_fixed_width_major">320dp</dimen>
  <dimen name="abc_dialog_fixed_width_minor">320dp</dimen>
  <dimen name="abc_dialog_list_padding_bottom_no_buttons">8dp</dimen>
  <dimen name="abc_dialog_list_padding_top_no_title">8dp</dimen>
  <dimen name="abc_dialog_padding_material">24dp</dimen>
  <dimen name="abc_dialog_padding_top_material">18dp</dimen>
  <dimen name="abc_dialog_title_divider_material">8dp</dimen>
  <dimen name="abc_dropdownitem_icon_width">32dp</dimen>
  <dimen name="abc_dropdownitem_text_padding_left">8dp</dimen>
  <dimen name="abc_dropdownitem_text_padding_right">8dp</dimen>
  <dimen name="abc_edit_text_inset_bottom_material">7dp</dimen>
  <dimen name="abc_edit_text_inset_horizontal_material">4dp</dimen>
  <dimen name="abc_edit_text_inset_top_material">10dp</dimen>
  <dimen name="abc_floating_window_z">16dp</dimen>
  <dimen name="abc_list_item_height_large_material">80dp</dimen>
  <dimen name="abc_list_item_height_material">64dp</dimen>
  <dimen name="abc_list_item_height_small_material">48dp</dimen>
  <dimen name="abc_panel_menu_list_width">296dp</dimen>
  <dimen name="abc_progress_bar_height_material">4dp</dimen>
  <dimen name="abc_search_view_preferred_height">48dp</dimen>
  <dimen name="abc_search_view_preferred_width">320dp</dimen>
  <dimen name="abc_seekbar_track_background_height_material">2dp</dimen>
  <dimen name="abc_seekbar_track_progress_height_material">2dp</dimen>
  <dimen name="abc_select_dialog_padding_start_material">20dp</dimen>
  <dimen name="abc_star_big">48dp</dimen>
  <dimen name="abc_star_medium">36dp</dimen>
  <dimen name="abc_star_small">16dp</dimen>
  <dimen name="abc_switch_padding">0px</dimen>
  <dimen name="abc_text_size_body_1_material">14sp</dimen>
  <dimen name="abc_text_size_body_2_material">14sp</dimen>
  <dimen name="abc_text_size_button_material">14sp</dimen>
  <dimen name="abc_text_size_caption_material">12sp</dimen>
  <dimen name="abc_text_size_display_1_material">34sp</dimen>
  <dimen name="abc_text_size_display_2_material">45sp</dimen>
  <dimen name="abc_text_size_display_3_material">56sp</dimen>
  <dimen name="abc_text_size_display_4_material">112sp</dimen>
  <dimen name="abc_text_size_headline_material">24sp</dimen>
  <dimen name="abc_text_size_large_material">22sp</dimen>
  <dimen name="abc_text_size_medium_material">18sp</dimen>
  <dimen name="abc_text_size_menu_header_material">14sp</dimen>
  <dimen name="abc_text_size_menu_material">16sp</dimen>
  <dimen name="abc_text_size_small_material">14sp</dimen>
  <dimen name="abc_text_size_subhead_material">16sp</dimen>
  <dimen name="abc_text_size_subtitle_material_toolbar">16dp</dimen>
  <dimen name="abc_text_size_title_material">20sp</dimen>
  <dimen name="abc_text_size_title_material_toolbar">20dp</dimen>
  <dimen name="action_bar_height">48dp</dimen>
  <dimen name="action_bar_size">16dp</dimen>
  <dimen name="activity_horizontal_margin">16dp</dimen>
  <dimen name="activity_vertical_margin">16dp</dimen>
  <dimen name="appcompat_dialog_background_inset">16dp</dimen>
  <dimen name="avatar_max_size">60dp</dimen>
  <dimen name="avatar_notification_size">48dp</dimen>
  <dimen name="avatar_size_default">50dp</dimen>
  <dimen name="avatar_size_in_contact">30dp</dimen>
  <dimen name="avatar_size_in_session">40dp</dimen>
  <dimen name="avatar_size_robot">40dp</dimen>
  <dimen name="barrage_offset">73dp</dimen>
  <dimen name="barrage_offset_nick">45dp</dimen>
  <dimen name="barrage_top_margin_176">176dp</dimen>
  <dimen name="barrage_top_margin_261">261dp</dimen>
  <dimen name="big_fnt">17sp</dimen>
  <dimen name="big_text_size">17sp</dimen>
  <dimen name="bill_item_time">40dp</dimen>
  <dimen name="bill_item_view_margin_end">15dp</dimen>
  <dimen name="bill_item_view_margin_start">15dp</dimen>
  <dimen name="bill_item_view_text_margin_start">15dp</dimen>
  <dimen name="bill_item_view_text_size">15sp</dimen>
  <dimen name="bill_item_view_under_line_height">0.5dp</dimen>
  <dimen name="bottom_component_margin_horizontal">6dp</dimen>
  <dimen name="browser_actions_context_menu_max_width">500dp</dimen>
  <dimen name="browser_actions_context_menu_min_padding">20dp</dimen>
  <dimen name="bubble_head_margin_horizontal">8dp</dimen>
  <dimen name="bubble_layout_margin_side">6dp</dimen>
  <dimen name="bubble_margin_top">2dp</dimen>
  <dimen name="bubble_time_layout_margin_bottom">8dp</dimen>
  <dimen name="bubble_time_layout_margin_top">18dp</dimen>
  <dimen name="cardview_compat_inset_shadow">1dp</dimen>
  <dimen name="cardview_default_elevation">2dp</dimen>
  <dimen name="cardview_default_radius">2dp</dimen>
  <dimen name="clock_face_margin_start">64dp</dimen>
  <dimen name="com_accountkit_agreement_text_margin_bottom">10dp</dimen>
  <dimen name="com_accountkit_agreement_text_margin_top">5dp</dimen>
  <dimen name="com_accountkit_agreement_text_size">11sp</dimen>
  <dimen name="com_accountkit_button_text_size">15sp</dimen>
  <dimen name="com_accountkit_content_margin_bottom">8dp</dimen>
  <dimen name="com_accountkit_content_margin_end">24dp</dimen>
  <dimen name="com_accountkit_content_margin_start">24dp</dimen>
  <dimen name="com_accountkit_content_max_width">350dp</dimen>
  <dimen name="com_accountkit_content_min_height">-1dp</dimen>
  <dimen name="com_accountkit_country_code_text_size">18sp</dimen>
  <dimen name="com_accountkit_icon_container_padding_bottom">25dp</dimen>
  <dimen name="com_accountkit_icon_container_padding_top">25dp</dimen>
  <dimen name="com_accountkit_icon_padding">15dp</dimen>
  <dimen name="com_accountkit_icon_padding_left">10dp</dimen>
  <dimen name="com_accountkit_icon_padding_right">10dp</dimen>
  <dimen name="com_accountkit_input_border">1dp</dimen>
  <dimen name="com_accountkit_input_corner_radius">0dp</dimen>
  <dimen name="com_accountkit_input_text_padding_bottom">10dp</dimen>
  <dimen name="com_accountkit_input_text_padding_end">12dp</dimen>
  <dimen name="com_accountkit_input_text_padding_start">12dp</dimen>
  <dimen name="com_accountkit_input_text_padding_top">10dp</dimen>
  <dimen name="com_accountkit_input_text_size">16sp</dimen>
  <dimen name="com_accountkit_progress_bar_size">86dp</dimen>
  <dimen name="com_accountkit_space_large">30dp</dimen>
  <dimen name="com_accountkit_space_medium">16dp</dimen>
  <dimen name="com_accountkit_spacer_normal">8dp</dimen>
  <dimen name="com_accountkit_spinner_item_padding_bottom">3dp</dimen>
  <dimen name="com_accountkit_spinner_item_padding_end">23dp</dimen>
  <dimen name="com_accountkit_spinner_item_padding_start">23dp</dimen>
  <dimen name="com_accountkit_spinner_item_padding_top">3dp</dimen>
  <dimen name="com_accountkit_spinner_triangle_margin">2dp</dimen>
  <dimen name="com_accountkit_text_size">15sp</dimen>
  <dimen name="com_accountkit_title_min_height">46dp</dimen>
  <dimen name="com_accountkit_title_text_size">20sp</dimen>
  <dimen name="com_accountkit_vertical_spacer_large_height">12dp</dimen>
  <dimen name="com_accountkit_vertical_spacer_small_height">12dp</dimen>
  <dimen name="com_facebook_auth_dialog_corner_radius">2dp</dimen>
  <dimen name="com_facebook_auth_dialog_corner_radius_oversized">4dp</dimen>
  <dimen name="com_facebook_button_corner_radius">4dp</dimen>
  <dimen name="com_facebook_button_login_corner_radius">3dp</dimen>
  <dimen name="com_facebook_likeboxcountview_border_radius">3dp</dimen>
  <dimen name="com_facebook_likeboxcountview_border_width">1dp</dimen>
  <dimen name="com_facebook_likeboxcountview_caret_height">3dp</dimen>
  <dimen name="com_facebook_likeboxcountview_caret_width">6dp</dimen>
  <dimen name="com_facebook_likeboxcountview_text_padding">6dp</dimen>
  <dimen name="com_facebook_likeboxcountview_text_size">11sp</dimen>
  <dimen name="com_facebook_likeview_edge_padding">2dp</dimen>
  <dimen name="com_facebook_likeview_internal_padding">6dp</dimen>
  <dimen name="com_facebook_likeview_text_size">11sp</dimen>
  <dimen name="com_facebook_profilepictureview_preset_size_large">180dp</dimen>
  <dimen name="com_facebook_profilepictureview_preset_size_normal">100dp</dimen>
  <dimen name="com_facebook_profilepictureview_preset_size_small">50dp</dimen>
  <dimen name="common_cover_round_size">5dp</dimen>
  <dimen name="compat_button_inset_horizontal_material">4dp</dimen>
  <dimen name="compat_button_inset_vertical_material">6dp</dimen>
  <dimen name="compat_button_padding_horizontal_material">8dp</dimen>
  <dimen name="compat_button_padding_vertical_material">4dp</dimen>
  <dimen name="compat_control_corner_material">2dp</dimen>
  <dimen name="compat_notification_large_icon_max_height">320dp</dimen>
  <dimen name="compat_notification_large_icon_max_width">320dp</dimen>
  <dimen name="crop__bar_height">56dp</dimen>
  <dimen name="custom_dialog_padding_vertical">15dp</dimen>
  <dimen name="dark_line_size">3px</dimen>
  <dimen name="def_drawer_elevation">10dp</dimen>
  <dimen name="def_height">50dp</dimen>
  <dimen name="default_dimension">100dp</dimen>
  <dimen name="design_appbar_elevation">4dp</dimen>
  <dimen name="design_bottom_navigation_active_item_max_width">168dp</dimen>
  <dimen name="design_bottom_navigation_active_item_min_width">96dp</dimen>
  <dimen name="design_bottom_navigation_active_text_size">14sp</dimen>
  <dimen name="design_bottom_navigation_elevation">8dp</dimen>
  <dimen name="design_bottom_navigation_height">56dp</dimen>
  <dimen name="design_bottom_navigation_icon_size">24dp</dimen>
  <dimen name="design_bottom_navigation_item_max_width">96dp</dimen>
  <dimen name="design_bottom_navigation_item_min_width">56dp</dimen>
  <dimen name="design_bottom_navigation_label_padding">10dp</dimen>
  <dimen name="design_bottom_navigation_margin">8dp</dimen>
  <dimen name="design_bottom_navigation_shadow_height">1dp</dimen>
  <dimen name="design_bottom_navigation_text_size">12sp</dimen>
  <dimen name="design_bottom_sheet_elevation">8dp</dimen>
  <dimen name="design_bottom_sheet_modal_elevation">16dp</dimen>
  <dimen name="design_bottom_sheet_peek_height_min">64dp</dimen>
  <dimen name="design_fab_border_width">0.5dp</dimen>
  <dimen name="design_fab_elevation">6dp</dimen>
  <dimen name="design_fab_image_size">24dp</dimen>
  <dimen name="design_fab_size_mini">40dp</dimen>
  <dimen name="design_fab_size_normal">56dp</dimen>
  <dimen name="design_fab_translation_z_hovered_focused">6dp</dimen>
  <dimen name="design_fab_translation_z_pressed">6dp</dimen>
  <dimen name="design_navigation_elevation">16dp</dimen>
  <dimen name="design_navigation_icon_padding">32dp</dimen>
  <dimen name="design_navigation_icon_size">24dp</dimen>
  <dimen name="design_navigation_item_horizontal_padding">16dp</dimen>
  <dimen name="design_navigation_item_icon_padding">32dp</dimen>
  <dimen name="design_navigation_item_vertical_padding">4dp</dimen>
  <dimen name="design_navigation_max_width">280dp</dimen>
  <dimen name="design_navigation_padding_bottom">8dp</dimen>
  <dimen name="design_navigation_separator_vertical_padding">8dp</dimen>
  <dimen name="design_snackbar_action_inline_max_width">128dp</dimen>
  <dimen name="design_snackbar_background_corner_radius">0dp</dimen>
  <dimen name="design_snackbar_elevation">6dp</dimen>
  <dimen name="design_snackbar_extra_spacing_horizontal">0dp</dimen>
  <dimen name="design_snackbar_max_width">-1px</dimen>
  <dimen name="design_snackbar_min_width">-1px</dimen>
  <dimen name="design_snackbar_padding_horizontal">12dp</dimen>
  <dimen name="design_snackbar_padding_vertical">14dp</dimen>
  <dimen name="design_snackbar_padding_vertical_2lines">16dp</dimen>
  <dimen name="design_snackbar_text_size">14sp</dimen>
  <dimen name="design_tab_max_width">264dp</dimen>
  <dimen name="design_tab_scrollable_min_width">72dp</dimen>
  <dimen name="design_tab_text_size">14sp</dimen>
  <dimen name="design_tab_text_size_2line">12sp</dimen>
  <dimen name="design_textinput_caption_translate_y">5dp</dimen>
  <dimen name="dialog_common_button_item_height">55dp</dimen>
  <dimen name="dialog_face_height">260dp</dimen>
  <dimen name="dialog_gift_height">380dp</dimen>
  <dimen name="dialog_list_height">450dp</dimen>
  <dimen name="dialog_list_title_diver">0.5dp</dimen>
  <dimen name="dialog_list_title_height">50dp</dimen>
  <dimen name="dialog_msg_min_height">50dp</dimen>
  <dimen name="dialog_msg_text_size">16sp</dimen>
  <dimen name="dialog_padding_vertical">20dp</dimen>
  <dimen name="dialog_share_height">275dp</dimen>
  <dimen name="dialog_text_margin_horizontal">15dp</dimen>
  <dimen name="dialog_voice_seek_height">107dp</dimen>
  <dimen name="dp_0">0dp</dimen>
  <dimen name="dp_1">1dp</dimen>
  <dimen name="dp_10">10dp</dimen>
  <dimen name="dp_100">100dp</dimen>
  <dimen name="dp_102">102dp</dimen>
  <dimen name="dp_104">104dp</dimen>
  <dimen name="dp_105">105dp</dimen>
  <dimen name="dp_106">106dp</dimen>
  <dimen name="dp_107">107dp</dimen>
  <dimen name="dp_108">108dp</dimen>
  <dimen name="dp_11">11dp</dimen>
  <dimen name="dp_110">110dp</dimen>
  <dimen name="dp_112">112dp</dimen>
  <dimen name="dp_114">114dp</dimen>
  <dimen name="dp_116">116dp</dimen>
  <dimen name="dp_12">12dp</dimen>
  <dimen name="dp_120">120dp</dimen>
  <dimen name="dp_121">121dp</dimen>
  <dimen name="dp_122">122dp</dimen>
  <dimen name="dp_124">124dp</dimen>
  <dimen name="dp_125">125dp</dimen>
  <dimen name="dp_126">126dp</dimen>
  <dimen name="dp_128">128dp</dimen>
  <dimen name="dp_13">13dp</dimen>
  <dimen name="dp_132">132dp</dimen>
  <dimen name="dp_135">135dp</dimen>
  <dimen name="dp_136">136dp</dimen>
  <dimen name="dp_14">14dp</dimen>
  <dimen name="dp_140">140dp</dimen>
  <dimen name="dp_15">15dp</dimen>
  <dimen name="dp_150">150dp</dimen>
  <dimen name="dp_1500">1500dp</dimen>
  <dimen name="dp_158">158dp</dimen>
  <dimen name="dp_16">16dp</dimen>
  <dimen name="dp_160">160dp</dimen>
  <dimen name="dp_161">161dp</dimen>
  <dimen name="dp_168">168dp</dimen>
  <dimen name="dp_17">17dp</dimen>
  <dimen name="dp_170">170dp</dimen>
  <dimen name="dp_175">175dp</dimen>
  <dimen name="dp_18">18dp</dimen>
  <dimen name="dp_180">180dp</dimen>
  <dimen name="dp_185">185dp</dimen>
  <dimen name="dp_19">19dp</dimen>
  <dimen name="dp_190">190dp</dimen>
  <dimen name="dp_195">195dp</dimen>
  <dimen name="dp_196">196dp</dimen>
  <dimen name="dp_197">197dp</dimen>
  <dimen name="dp_1_5">1.5dp</dimen>
  <dimen name="dp_2">2dp</dimen>
  <dimen name="dp_20">20dp</dimen>
  <dimen name="dp_200">200dp</dimen>
  <dimen name="dp_201">201dp</dimen>
  <dimen name="dp_206">206dp</dimen>
  <dimen name="dp_208">208dp</dimen>
  <dimen name="dp_21">21dp</dimen>
  <dimen name="dp_210">210dp</dimen>
  <dimen name="dp_214">214dp</dimen>
  <dimen name="dp_216">216dp</dimen>
  <dimen name="dp_218">218dp</dimen>
  <dimen name="dp_22">22dp</dimen>
  <dimen name="dp_220">220dp</dimen>
  <dimen name="dp_225">225dp</dimen>
  <dimen name="dp_228">228dp</dimen>
  <dimen name="dp_23">23dp</dimen>
  <dimen name="dp_230">230dp</dimen>
  <dimen name="dp_24">24dp</dimen>
  <dimen name="dp_240">240dp</dimen>
  <dimen name="dp_248">248dp</dimen>
  <dimen name="dp_25">25dp</dimen>
  <dimen name="dp_250">250dp</dimen>
  <dimen name="dp_257">257dp</dimen>
  <dimen name="dp_26">26dp</dimen>
  <dimen name="dp_260">260dp</dimen>
  <dimen name="dp_27">27dp</dimen>
  <dimen name="dp_270">270dp</dimen>
  <dimen name="dp_275">275dp</dimen>
  <dimen name="dp_276">276dp</dimen>
  <dimen name="dp_28">28dp</dimen>
  <dimen name="dp_280">280dp</dimen>
  <dimen name="dp_29">29dp</dimen>
  <dimen name="dp_290">290dp</dimen>
  <dimen name="dp_293">293dp</dimen>
  <dimen name="dp_3">3dp</dimen>
  <dimen name="dp_30">30dp</dimen>
  <dimen name="dp_300">300dp</dimen>
  <dimen name="dp_305">305dp</dimen>
  <dimen name="dp_31">31dp</dimen>
  <dimen name="dp_312">312dp</dimen>
  <dimen name="dp_313">313dp</dimen>
  <dimen name="dp_315">315dp</dimen>
  <dimen name="dp_32">32dp</dimen>
  <dimen name="dp_320">320dp</dimen>
  <dimen name="dp_33">33dp</dimen>
  <dimen name="dp_34">34dp</dimen>
  <dimen name="dp_345">345dp</dimen>
  <dimen name="dp_35">35dp</dimen>
  <dimen name="dp_350">350dp</dimen>
  <dimen name="dp_36">36dp</dimen>
  <dimen name="dp_360">360dp</dimen>
  <dimen name="dp_37">37dp</dimen>
  <dimen name="dp_375">375dp</dimen>
  <dimen name="dp_38">38dp</dimen>
  <dimen name="dp_39">39dp</dimen>
  <dimen name="dp_4">4dp</dimen>
  <dimen name="dp_40">40dp</dimen>
  <dimen name="dp_400">400dp</dimen>
  <dimen name="dp_41">41dp</dimen>
  <dimen name="dp_42">42dp</dimen>
  <dimen name="dp_43">43dp</dimen>
  <dimen name="dp_44">44dp</dimen>
  <dimen name="dp_45">45dp</dimen>
  <dimen name="dp_450">450dp</dimen>
  <dimen name="dp_46">46dp</dimen>
  <dimen name="dp_47">47dp</dimen>
  <dimen name="dp_48">48dp</dimen>
  <dimen name="dp_487">487dp</dimen>
  <dimen name="dp_49">49dp</dimen>
  <dimen name="dp_5">5dp</dimen>
  <dimen name="dp_50">50dp</dimen>
  <dimen name="dp_51">51dp</dimen>
  <dimen name="dp_52">52dp</dimen>
  <dimen name="dp_53">53dp</dimen>
  <dimen name="dp_54">54dp</dimen>
  <dimen name="dp_55">55dp</dimen>
  <dimen name="dp_56">56dp</dimen>
  <dimen name="dp_57">57dp</dimen>
  <dimen name="dp_58">58dp</dimen>
  <dimen name="dp_6">6dp</dimen>
  <dimen name="dp_60">60dp</dimen>
  <dimen name="dp_61">61dp</dimen>
  <dimen name="dp_62">62dp</dimen>
  <dimen name="dp_64">64dp</dimen>
  <dimen name="dp_65">65dp</dimen>
  <dimen name="dp_66">66dp</dimen>
  <dimen name="dp_67">67dp</dimen>
  <dimen name="dp_68">68dp</dimen>
  <dimen name="dp_7">7dp</dimen>
  <dimen name="dp_70">70dp</dimen>
  <dimen name="dp_72">72dp</dimen>
  <dimen name="dp_73">73dp</dimen>
  <dimen name="dp_74">74dp</dimen>
  <dimen name="dp_75">75dp</dimen>
  <dimen name="dp_76">76dp</dimen>
  <dimen name="dp_77">77dp</dimen>
  <dimen name="dp_78">78dp</dimen>
  <dimen name="dp_7_5">7.5dp</dimen>
  <dimen name="dp_8">8dp</dimen>
  <dimen name="dp_80">80dp</dimen>
  <dimen name="dp_81">81dp</dimen>
  <dimen name="dp_82">82dp</dimen>
  <dimen name="dp_83">83dp</dimen>
  <dimen name="dp_84">84dp</dimen>
  <dimen name="dp_85">85dp</dimen>
  <dimen name="dp_86">86dp</dimen>
  <dimen name="dp_88">88dp</dimen>
  <dimen name="dp_9">9dp</dimen>
  <dimen name="dp_90">90dp</dimen>
  <dimen name="dp_91">91dp</dimen>
  <dimen name="dp_92">92dp</dimen>
  <dimen name="dp_93">93dp</dimen>
  <dimen name="dp_95">95dp</dimen>
  <dimen name="dp_96">96dp</dimen>
  <dimen name="dp_97">97dp</dimen>
  <dimen name="dp_98">98dp</dimen>
  <dimen name="dp_half">0.5dp</dimen>
  <dimen name="fastscroll_default_thickness">8dp</dimen>
  <dimen name="fastscroll_margin">0dp</dimen>
  <dimen name="fastscroll_minimum_range">50dp</dimen>
  <dimen name="font_larger">16sp</dimen>
  <dimen name="gift_selector_stroke_width">0.5dp</dimen>
  <dimen name="input_panel_image_margin_bottom">3dp</dimen>
  <dimen name="input_panel_image_margin_top">20dp</dimen>
  <dimen name="isetting_item_height">55dp</dimen>
  <dimen name="isetting_item_padding_left">15dp</dimen>
  <dimen name="isetting_item_padding_right">15dp</dimen>
  <dimen name="item_touch_helper_max_drag_scroll_per_frame">20dp</dimen>
  <dimen name="item_touch_helper_swipe_escape_max_velocity">800dp</dimen>
  <dimen name="item_touch_helper_swipe_escape_velocity">120dp</dimen>
  <dimen name="ksw_md_thumb_ripple_size">42dp</dimen>
  <dimen name="ksw_md_thumb_shadow_inset">11dp</dimen>
  <dimen name="ksw_md_thumb_shadow_inset_bottom">10dp</dimen>
  <dimen name="ksw_md_thumb_shadow_inset_top">11dp</dimen>
  <dimen name="ksw_md_thumb_shadow_offset">2dp</dimen>
  <dimen name="ksw_md_thumb_shadow_size">21dp</dimen>
  <dimen name="ksw_md_thumb_solid_inset">11dp</dimen>
  <dimen name="ksw_md_thumb_solid_size">20dp</dimen>
  <dimen name="layout_come_msg_width">320dp</dimen>
  <dimen name="light_line_size">1px</dimen>
  <dimen name="m3_alert_dialog_action_bottom_padding">14dp</dimen>
  <dimen name="m3_alert_dialog_action_top_padding">14dp</dimen>
  <dimen name="m3_alert_dialog_corner_size">28dp</dimen>
  <dimen name="m3_alert_dialog_icon_margin">16dp</dimen>
  <dimen name="m3_alert_dialog_icon_size">24dp</dimen>
  <dimen name="m3_alert_dialog_title_bottom_margin">16dp</dimen>
  <dimen name="m3_appbar_expanded_title_margin_bottom">16dp</dimen>
  <dimen name="m3_appbar_expanded_title_margin_horizontal">16dp</dimen>
  <dimen name="m3_appbar_scrim_height_trigger">96dp</dimen>
  <dimen name="m3_appbar_scrim_height_trigger_large">112dp</dimen>
  <dimen name="m3_appbar_scrim_height_trigger_medium">112dp</dimen>
  <dimen name="m3_appbar_size_compact">64dp</dimen>
  <dimen name="m3_appbar_size_large">152dp</dimen>
  <dimen name="m3_appbar_size_medium">112dp</dimen>
  <dimen name="m3_badge_horizontal_offset">1.5dp</dimen>
  <dimen name="m3_badge_radius">3dp</dimen>
  <dimen name="m3_badge_vertical_offset">1.5dp</dimen>
  <dimen name="m3_badge_with_text_horizontal_offset">3dp</dimen>
  <dimen name="m3_badge_with_text_radius">7dp</dimen>
  <dimen name="m3_badge_with_text_vertical_offset">4dp</dimen>
  <dimen name="m3_bottom_nav_item_active_indicator_height">32dp</dimen>
  <dimen name="m3_bottom_nav_item_active_indicator_margin_horizontal">4dp</dimen>
  <dimen name="m3_bottom_nav_item_active_indicator_width">64dp</dimen>
  <dimen name="m3_bottom_nav_item_padding_bottom">16dp</dimen>
  <dimen name="m3_bottom_nav_item_padding_top">12dp</dimen>
  <dimen name="m3_bottom_nav_min_height">80dp</dimen>
  <dimen name="m3_bottomappbar_fab_cradle_margin">6dp</dimen>
  <dimen name="m3_bottomappbar_fab_cradle_rounded_corner_radius">4dp</dimen>
  <dimen name="m3_bottomappbar_fab_cradle_vertical_offset">12dp</dimen>
  <dimen name="m3_btn_dialog_btn_min_width">64dp</dimen>
  <dimen name="m3_btn_dialog_btn_spacing">8dp</dimen>
  <dimen name="m3_btn_disabled_elevation">0dp</dimen>
  <dimen name="m3_btn_disabled_translation_z">0dp</dimen>
  <dimen name="m3_btn_elevated_btn_elevation">1dp</dimen>
  <dimen name="m3_btn_elevation">0dp</dimen>
  <dimen name="m3_btn_icon_btn_padding_left">16dp</dimen>
  <dimen name="m3_btn_icon_btn_padding_right">24dp</dimen>
  <dimen name="m3_btn_icon_only_default_padding">10dp</dimen>
  <dimen name="m3_btn_icon_only_default_size">20dp</dimen>
  <dimen name="m3_btn_icon_only_icon_padding">0dp</dimen>
  <dimen name="m3_btn_icon_only_min_width">20dp</dimen>
  <dimen name="m3_btn_inset">4dp</dimen>
  <dimen name="m3_btn_max_width">320dp</dimen>
  <dimen name="m3_btn_padding_bottom">6dp</dimen>
  <dimen name="m3_btn_padding_left">24dp</dimen>
  <dimen name="m3_btn_padding_right">24dp</dimen>
  <dimen name="m3_btn_padding_top">6dp</dimen>
  <dimen name="m3_btn_stroke_size">1dp</dimen>
  <dimen name="m3_btn_text_btn_icon_padding_left">12dp</dimen>
  <dimen name="m3_btn_text_btn_icon_padding_right">16dp</dimen>
  <dimen name="m3_btn_text_btn_padding_left">12dp</dimen>
  <dimen name="m3_btn_text_btn_padding_right">12dp</dimen>
  <dimen name="m3_btn_translation_z_base">0dp</dimen>
  <dimen name="m3_btn_translation_z_hovered">1dp</dimen>
  <dimen name="m3_card_elevated_dragged_z">7dp</dimen>
  <dimen name="m3_card_elevated_hovered_z">2dp</dimen>
  <dimen name="m3_card_stroke_width">1dp</dimen>
  <dimen name="m3_chip_checked_hovered_translation_z">1dp</dimen>
  <dimen name="m3_chip_corner_size">8dp</dimen>
  <dimen name="m3_chip_disabled_translation_z">-1dp</dimen>
  <dim
<!-- truncated -->
</resources>
```

## res/values/bools.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <bool name="abc_action_bar_embed_tabs">true</bool>
  <bool name="abc_config_actionMenuItemAllCaps">true</bool>
  <bool name="enable_system_alarm_service_default">false</bool>
  <bool name="enable_system_foreground_service_default">true</bool>
  <bool name="enable_system_job_service_default">true</bool>
  <bool name="mtrl_btn_textappearance_all_caps">true</bool>
  <bool name="workmanager_test_configuration">false</bool>
</resources>
```

## res/values/integers.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <integer name="abc_config_activityDefaultDur">220</integer>
  <integer name="abc_config_activityShortDur">150</integer>
  <integer name="app_bar_elevation_anim_duration">150</integer>
  <integer name="bottom_sheet_slide_duration">150</integer>
  <integer name="cancel_button_image_alpha">127</integer>
  <integer name="config_tooltipAnimTime">150</integer>
  <integer name="design_snackbar_text_max_lines">2</integer>
  <integer name="design_tab_indicator_anim_duration_ms">300</integer>
  <integer name="google_play_services_version">12451000</integer>
  <integer name="hide_password_duration">320</integer>
  <integer name="m3_btn_anim_delay_ms">100</integer>
  <integer name="m3_btn_anim_duration_ms">100</integer>
  <integer name="m3_card_anim_delay_ms">75</integer>
  <integer name="m3_card_anim_duration_ms">120</integer>
  <integer name="m3_chip_anim_duration">100</integer>
  <integer name="m3_sys_motion_duration_100">100</integer>
  <integer name="m3_sys_motion_duration_1000">1000</integer>
  <integer name="m3_sys_motion_duration_150">150</integer>
  <integer name="m3_sys_motion_duration_200">200</integer>
  <integer name="m3_sys_motion_duration_250">250</integer>
  <integer name="m3_sys_motion_duration_300">300</integer>
  <integer name="m3_sys_motion_duration_350">350</integer>
  <integer name="m3_sys_motion_duration_400">400</integer>
  <integer name="m3_sys_motion_duration_450">450</integer>
  <integer name="m3_sys_motion_duration_50">50</integer>
  <integer name="m3_sys_motion_duration_500">500</integer>
  <integer name="m3_sys_motion_duration_550">550</integer>
  <integer name="m3_sys_motion_duration_600">600</integer>
  <integer name="m3_sys_motion_duration_700">700</integer>
  <integer name="m3_sys_motion_duration_800">800</integer>
  <integer name="m3_sys_motion_duration_900">900</integer>
  <integer name="m3_sys_motion_path">0</integer>
  <integer name="material_motion_duration_long_1">300</integer>
  <integer name="material_motion_duration_long_2">350</integer>
  <integer name="material_motion_duration_medium_1">200</integer>
  <integer name="material_motion_duration_medium_2">250</integer>
  <integer name="material_motion_duration_short_1">75</integer>
  <integer name="material_motion_duration_short_2">150</integer>
  <integer name="material_motion_path">0</integer>
  <integer name="mtrl_badge_max_character_count">4</integer>
  <integer name="mtrl_btn_anim_delay_ms">100</integer>
  <integer name="mtrl_btn_anim_duration_ms">100</integer>
  <integer name="mtrl_calendar_header_orientation">1</integer>
  <integer name="mtrl_calendar_selection_text_lines">1</integer>
  <integer name="mtrl_calendar_year_selector_span">3</integer>
  <integer name="mtrl_card_anim_delay_ms">75</integer>
  <integer name="mtrl_card_anim_duration_ms">120</integer>
  <integer name="mtrl_chip_anim_duration">100</integer>
  <integer name="mtrl_tab_indicator_anim_duration_ms">250</integer>
  <integer name="mtrl_view_gone">2</integer>
  <integer name="mtrl_view_invisible">1</integer>
  <integer name="mtrl_view_visible">0</integer>
  <integer name="show_password_duration">200</integer>
  <integer name="status_bar_notification_info_maxnum">999</integer>
  <integer name="ucrop_progress_loading_anim_time">1500</integer>
</resources>
```

## res/values/ids.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <item type="id" name="ALT" />
  <item type="id" name="Audio" />
  <item type="id" name="AudioRoom" />
  <item type="id" name="BL_TR" />
  <item type="id" name="BOTTOM_END" />
  <item type="id" name="BOTTOM_START" />
  <item type="id" name="BOTTOM_TOP" />
  <item type="id" name="BR_TL" />
  <item type="id" name="Backward" />
  <item type="id" name="BaseQuickAdapter_databinding_support" />
  <item type="id" name="BaseQuickAdapter_dragging_support" />
  <item type="id" name="BaseQuickAdapter_swiping_support" />
  <item type="id" name="BaseQuickAdapter_viewholder_support" />
  <item type="id" name="CTRL" />
  <item type="id" name="Clear" />
  <item type="id" name="END" />
  <item type="id" name="FUNCTION" />
  <item type="id" name="False" />
  <item type="id" name="Forward" />
  <item type="id" name="Game" />
  <item type="id" name="GameVideoRoom" />
  <item type="id" name="LEFT_RIGHT" />
  <item type="id" name="META" />
  <item type="id" name="MIC_GUEST" />
  <item type="id" name="MIC_OWNER" />
  <item type="id" name="MULTI" />
  <item type="id" name="Multi" />
  <item type="id" name="MultiVideoRoom" />
  <item type="id" name="NONE" />
  <item type="id" name="NO_DEBUG" />
  <item type="id" name="RIGHT_LEFT" />
  <item type="id" name="SHIFT" />
  <item type="id" name="SHOW_ALL" />
  <item type="id" name="SHOW_PATH" />
  <item type="id" name="SHOW_PROGRESS" />
  <item type="id" name="SINGLE" />
  <item type="id" name="SINGLE_IRREVOCABLY" />
  <item type="id" name="START" />
  <item type="id" name="SYM" />
  <item type="id" name="SoloVideoRoom" />
  <item type="id" name="TL_BR" />
  <item type="id" name="TOP_BOTTOM" />
  <item type="id" name="TOP_END" />
  <item type="id" name="TOP_START" />
  <item type="id" name="TR_BL" />
  <item type="id" name="True" />
  <item type="id" name="Video" />
  <item type="id" name="about_me_ll" />
  <item type="id" name="about_slogan" />
  <item type="id" name="accelerate" />
  <item type="id" name="accessibility_action_clickable_span" />
  <item type="id" name="accessibility_custom_action_0" />
  <item type="id" name="accessibility_custom_action_1" />
  <item type="id" name="accessibility_custom_action_10" />
  <item type="id" name="accessibility_custom_action_11" />
  <item type="id" name="accessibility_custom_action_12" />
  <item type="id" name="accessibility_custom_action_13" />
  <item type="id" name="accessibility_custom_action_14" />
  <item type="id" name="accessibility_custom_action_15" />
  <item type="id" name="accessibility_custom_action_16" />
  <item type="id" name="accessibility_custom_action_17" />
  <item type="id" name="accessibility_custom_action_18" />
  <item type="id" name="accessibility_custom_action_19" />
  <item type="id" name="accessibility_custom_action_2" />
  <item type="id" name="accessibility_custom_action_20" />
  <item type="id" name="accessibility_custom_action_21" />
  <item type="id" name="accessibility_custom_action_22" />
  <item type="id" name="accessibility_custom_action_23" />
  <item type="id" name="accessibility_custom_action_24" />
  <item type="id" name="accessibility_custom_action_25" />
  <item type="id" name="accessibility_custom_action_26" />
  <item type="id" name="accessibility_custom_action_27" />
  <item type="id" name="accessibility_custom_action_28" />
  <item type="id" name="accessibility_custom_action_29" />
  <item type="id" name="accessibility_custom_action_3" />
  <item type="id" name="accessibility_custom_action_30" />
  <item type="id" name="accessibility_custom_action_31" />
  <item type="id" name="accessibility_custom_action_4" />
  <item type="id" name="accessibility_custom_action_5" />
  <item type="id" name="accessibility_custom_action_6" />
  <item type="id" name="accessibility_custom_action_7" />
  <item type="id" name="accessibility_custom_action_8" />
  <item type="id" name="accessibility_custom_action_9" />
  <item type="id" name="accumulative_division_l" />
  <item type="id" name="action0" />
  <item type="id" name="action_bar" />
  <item type="id" name="action_bar_activity_content" />
  <item type="id" name="action_bar_container" />
  <item type="id" name="action_bar_right_clickable_textview" />
  <item type="id" name="action_bar_root" />
  <item type="id" name="action_bar_spinner" />
  <item type="id" name="action_bar_subtitle" />
  <item type="id" name="action_bar_title" />
  <item type="id" name="action_container" />
  <item type="id" name="action_context_bar" />
  <item type="id" name="action_divider" />
  <item type="id" name="action_image" />
  <item type="id" name="action_menu_divider" />
  <item type="id" name="action_menu_presenter" />
  <item type="id" name="action_mode_bar" />
  <item type="id" name="action_mode_bar_stub" />
  <item type="id" name="action_mode_close_button" />
  <item type="id" name="action_search" />
  <item type="id" name="action_text" />
  <item type="id" name="actions" />
  <item type="id" name="actionsLayout" />
  <item type="id" name="actions_page_indicator" />
  <item type="id" name="activity_chooser_view_content" />
  <item type="id" name="add" />
  <item type="id" name="add_btn" />
  <item type="id" name="add_fans_tv" />
  <item type="id" name="adjust_height" />
  <item type="id" name="adjust_width" />
  <item type="id" name="alertTitle" />
  <item type="id" name="aligned" />
  <item type="id" name="all" />
  <item type="id" name="always" />
  <item type="id" name="animateToEnd" />
  <item type="id" name="animateToStart" />
  <item type="id" name="animation_view" />
  <item type="id" name="animator" />
  <item type="id" name="announce_content" />
  <item type="id" name="announce_create_time" />
  <item type="id" name="announce_title" />
  <item type="id" name="app_bar_layout" />
  <item type="id" name="appbar_view" />
  <item type="id" name="arc" />
  <item type="id" name="artist_name" />
  <item type="id" name="asConfigured" />
  <item type="id" name="async" />
  <item type="id" name="attention_img" />
  <item type="id" name="attention_iv" />
  <item type="id" name="audioRecord" />
  <item type="id" name="auto" />
  <item type="id" name="autoComplete" />
  <item type="id" name="autoCompleteToEnd" />
  <item type="id" name="autoCompleteToStart" />
  <item type="id" name="automatic" />
  <item type="id" name="avatar" />
  <item type="id" name="avatar_bg_iv" />
  <item type="id" name="avatar_container" />
  <item type="id" name="avatar_frame" />
  <item type="id" name="avatar_image" />
  <item type="id" name="avatar_iv" />
  <item type="id" name="avatar_list" />
  <item type="id" name="avatar_next_image_view" />
  <item type="id" name="avatar_rv_list" />
  <item type="id" name="avatar_stack_view" />
  <item type="id" name="avatar_text_view" />
  <item type="id" name="b_first" />
  <item type="id" name="b_flag" />
  <item type="id" name="b_level" />
  <item type="id" name="b_medal" />
  <item type="id" name="b_second" />
  <item type="id" name="b_supporter" />
  <item type="id" name="b_three" />
  <item type="id" name="b_top" />
  <item type="id" name="b_tv" />
  <item type="id" name="background" />
  <item type="id" name="banner" />
  <item type="id" name="banner_container" />
  <item type="id" name="banner_view" />
  <item type="id" name="barrage_view" />
  <item type="id" name="barrier" />
  <item type="id" name="baseContentView" />
  <item type="id" name="baseRootView" />
  <item type="id" name="baseline" />
  <item type="id" name="beauty_bar_value_tv" />
  <item type="id" name="beauty_big_eyes_fcb" />
  <item type="id" name="beauty_buffing_fcb" />
  <item type="id" name="beauty_face_lift_fcb" />
  <item type="id" name="beauty_iv" />
  <item type="id" name="beauty_seek_bar" />
  <item type="id" name="beauty_skin_fcb" />
  <item type="id" name="beauty_tv" />
  <item type="id" name="beginOnFirstDraw" />
  <item type="id" name="beginning" />
  <item type="id" name="beholder_tv" />
  <item type="id" name="beholder_tv_title" />
  <item type="id" name="benefactor_avatar" />
  <item type="id" name="benefactor_nick" />
  <item type="id" name="bevel" />
  <item type="id" name="bg" />
  <item type="id" name="bg_animate" />
  <item type="id" name="bg_bottom" />
  <item type="id" name="bg_entrancefee" />
  <item type="id" name="bg_image" />
  <item type="id" name="bg_layout" />
  <item type="id" name="bg_level" />
  <item type="id" name="bg_maxplayer" />
  <item type="id" name="bg_mine_hint" />
  <item type="id" name="bg_pedestal" />
  <item type="id" name="bg_rule" />
  <item type="id" name="bg_task" />
  <item type="id" name="bg_wallet" />
  <item type="id" name="binding_ll" />
  <item type="id" name="birth_text_view" />
  <item type="id" name="black_layout" />
  <item type="id" name="blank" />
  <item type="id" name="blank_rule" />
  <item type="id" name="blank_task" />
  <item type="id" name="blocking" />
  <item type="id" name="bonus_num" />
  <item type="id" name="bonus_num_total" />
  <item type="id" name="bottom" />
  <item type="id" name="bottom_line" />
  <item type="id" name="bottom_nar_bar" />
  <item type="id" name="bottom_view" />
  <item type="id" name="bounce" />
  <item type="id" name="box_count" />
  <item type="id" name="browser_actions_header_text" />
  <item type="id" name="browser_actions_menu_item_icon" />
  <item type="id" name="browser_actions_menu_item_text" />
  <item type="id" name="browser_actions_menu_items" />
  <item type="id" name="browser_actions_menu_view" />
  <item type="id" name="bt_cancel" />
  <item type="id" name="bt_confirm" />
  <item type="id" name="bt_ok" />
  <item type="id" name="bt_renew" />
  <item type="id" name="bt_search" />
  <item type="id" name="btn" />
  <item type="id" name="btnAlSelected" />
  <item type="id" name="btnCheck" />
  <item type="id" name="btnOk" />
  <item type="id" name="btnSelect" />
  <item type="id" name="btn_back" />
  <item type="id" name="btn_binder_request" />
  <item type="id" name="btn_cancel" />
  <item type="id" name="btn_close" />
  <item type="id" name="btn_commit" />
  <item type="id" name="btn_confirm" />
  <item type="id" name="btn_detail" />
  <item type="id" name="btn_done" />
  <item type="id" name="btn_enter" />
  <item type="id" name="btn_join" />
  <item type="id" name="btn_minimize" />
  <item type="id" name="btn_modify" />
  <item type="id" name="btn_ok" />
  <item type="id" name="btn_rank" />
  <item type="id" name="btn_room_lian_micro_audio" />
  <item type="id" name="btn_room_lian_micro_cancel" />
  <item type="id" name="btn_room_lian_micro_video" />
  <item type="id" name="btn_room_video_micro_guest_down_mic" />
  <item type="id" name="btn_rule" />
  <item type="id" name="btn_send" />
  <item type="id" name="btn_start" />
  <item type="id" name="bu_invite" />
  <item type="id" name="button" />
  <item type="id" name="buttonAudioMessage" />
  <item type="id" name="buttonMoreFuntionInText" />
  <item type="id" name="buttonPanel" />
  <item type="id" name="buttonSend" />
  <item type="id" name="buttonSendMessage" />
  <item type="id" name="buttonTextMessage" />
  <item type="id" name="buy" />
  <item type="id" name="bvp_layout_indicator" />
  <item type="id" name="cache_measures" />
  <item type="id" name="cancel_action" />
  <item type="id" name="cancel_btn" />
  <item type="id" name="cancel_button" />
  <item type="id" name="car_name_line_view" />
  <item type="id" name="car_wall_recycler_view" />
  <item type="id" name="card_chat" />
  <item type="id" name="card_follow" />
  <item type="id" name="card_live" />
  <item type="id" name="cb_gift_all" />
  <item type="id" name="cb_member_select" />
  <item type="id" name="cb_original" />
  <item type="id" name="center" />
  <item type="id" name="centerCrop" />
  <item type="id" name="centerInside" />
  <item type="id" name="center_horizontal" />
  <item type="id" name="center_vertical" />
  <item type="id" name="chain" />
  <item type="id" name="chains" />
  <item type="id" name="changing" />
  <item type="id" name="charm_ranking_bt" />
  <item type="id" name="charm_tv" />
  <item type="id" name="check_box_name_tv" />
  <item type="id" name="check_box_select_iv" />
  <item type="id" name="check_box_src_iv" />
  <item type="id" name="checkbox" />
  <item type="id" name="checked" />
  <item type="id" name="chip" />
  <item type="id" name="chip1" />
  <item type="id" name="chip2" />
  <item type="id" name="chip3" />
  <item type="id" name="chip_group" />
  <item type="id" name="chronometer" />
  <item type="id" name="circle" />
  <item type="id" name="circle_center" />
  <item type="id" name="civ_avatar" />
  <item type="id" name="ck_all_state" />
  <item type="id" name="ck_hide_state" />
  <item type="id" name="ck_pos_owner" />
  <item type="id" name="cl_avatar" />
  <item type="id" name="cl_container" />
  <item type="id" name="cl_content" />
  <item type="id" name="cl_master_root" />
  <item type="id" name="cl_video_micro_guest" />
  <item type="id" name="clear_cache_ll" />
  <item type="id" name="clear_screen_view" />
  <item type="id" name="clear_text" />
  <item type="id" name="clip_horizontal" />
  <item type="id" name="clip_vertical" />
  <item type="id" name="clockwise" />
  <item type="id" name="close_tv" />
  <item type="id" name="cmv_msg" />
  <item type="id" name="code_edt" />
  <item type="id" name="code_get_tv" />
  <item type="id" name="collapseActionView" />
  <item type="id" name="collapsing_view" />
  <item type="id" name="color" />
  <item type="id" name="com_accountkit_accountkit_verify_number" />
  <item type="id" name="com_accountkit_background" />
  <item type="id" name="com_accountkit_check_email_button" />
  <item type="id" name="com_accountkit_check_inbox_prompt" />
  <item type="id" name="com_accountkit_confirmation_code_1" />
  <item type="id" name="com_accountkit_confirmation_code_2" />
  <item type="id" name="com_accountkit_confirmation_code_3" />
  <item type="id" name="com_accountkit_confirmation_code_4" />
  <item type="id" name="com_accountkit_confirmation_code_5" />
  <item type="id" name="com_accountkit_confirmation_code_6" />
  <item type="id" name="com_accountkit_confirmation_code_agreement" />
  <item type="id" name="com_accountkit_content_bottom_fragment" />
  <item type="id" name="com_accountkit_content_bottom_keyboard_fragment" />
  <item type="id" name="com_accountkit_content_bottom_text_fragment" />
  <item type="id" name="com_accountkit_content_center_fragment" />
  <item type="id" name="com_accountkit_content_top_fragment" />
  <item type="id" name="com_accountkit_content_top_text_fragment" />
  <item type="id" name="com_accountkit_content_view" />
  <item type="id" name="com_accountkit_country_code" />
  <item type="id" name="com_accountkit_email" />
  <item type="id" name="com_accountkit_email_layout" />
  <item type="id" name="com_accountkit_footer_fragment" />
  <item type="id" name="com_accountkit_header_fragment" />
  <item type="id" name="com_accountkit_icon_view" />
  <item type="id" name="com_accountkit_next_button" />
  <item type="id" name="com_accountkit_phone_number" />
  <item type="id" name="com_accountkit_resend_button" />
  <item type="id" name="com_accountkit_retry_button" />
  <item type="id" name="com_accountkit_retry_email_button" />
  <item type="id" name="com_accountkit_scroll_view" />
  <item type="id" name="com_accountkit_send_in_fb_button" />
  <item type="id" name="com_accountkit_space" />
  <item type="id" name="com_accountkit_start_over_button" />
  <item type="id" name="com_accountkit_switch_method" />
  <item type="id" name="com_accountkit_text" />
  <item type="id" name="com_accountkit_title" />
  <item type="id" name="com_accountkit_use_whatsapp_button" />
  <item type="id" name="com_facebook_body_frame" />
  <item type="id" name="com_facebook_button_xout" />
  <item type="id" name="com_facebook_device_auth_instructions" />
  <item type="id" name="com_facebook_fragment_container" />
  <item type="id" name="com_facebook_login_fragment_progress_bar" />
  <item type="id" name="com_facebook_smart_instructions_0" />
  <item type="id" name="com_facebook_smart_instructions_or" />
  <item type="id" name="com_facebook_tooltip_bubble_view_bottom_pointer" />
  <item type="id" name="com_facebook_tooltip_bubble_view_text_body" />
  <item type="id" name="com_facebook_tooltip_bubble_view_top_pointer" />
  <item type="id" name="combo_view" />
  <item type="id" name="commit_btn" />
  <item type="id" name="common_id_recycler_view" />
  <item type="id" name="common_id_state_layout" />
  <item type="id" name="common_id_swipe_refresh_layout" />
  <item type="id" name="compress" />
  <item type="id" name="confirm_button" />
  <item type="id" name="confirmation_code" />
  <item type="id" name="contact" />
  <item type="id" name="contact_list_view" />
  <item type="id" name="contact_select_area" />
  <item type="id" name="contact_select_area_grid" />
  <item type="id" name="contact_select_area_image" />
  <item type="id" name="contact_select_back" />
  <item type="id" name="contact_us_tv" />
  <item type="id" name="container" />
  <item type="id" name="container_view" />
  <item type="id" name="content" />
  <item type="id" name="contentPanel" />
  <item type="id" name="content_info" />
  <item type="id" name="content_layout" />
  <item type="id" name="content_middle" />
  <item type="id" name="content_rule" />
  <item type="id" name="contiguous" />
  <item type="id" name="control_download_btn" />
  <item type="id" name="controls_shadow" />
  <item type="id" name="controls_wrapper" />
  <item type="id" name="coordinator" />
  <item type="id" name="coordinator_view" />
  <item type="id" name="copy_id" />
  <item type="id" name="cos" />
  <item type="id" name="countTv" />
  <item type="id" name="counterclockwise" />
  <item type="id" name="country_code" />
  <item type="id" name="country_text_view" />
  <item type="id" name="couple_banner_view" />
  <item type="id" name="couple_view" />
  <item type="id" name="crop_image" />
  <item type="id" name="cropable_image_view" />
  <item type="id" name="custom" />
  <item type="id" name="customPanel" />
  <item type="id" name="custom_dialog_text_view" />
  <item type="id" name="cut" />
  <item type="id" name="dark" />
  <item type="id" name="dash" />
  <item type="id" name="dataBinding" />
  <item type="id" name="date" />
  <item type="id" name="date_picker_actions" />
  <item type="id" name="date_picker_day" />
  <item type="id" name="date_picker_header" />
  <item type="id" name="date_picker_month" />
  <item type="id" name="date_picker_month_and_day" />
  <item type="id" name="date_picker_year" />
  <item type="id" name="day" />
  <item type="id" name="day_picker_selected_date_layout" />
  <item type="id" name="decelerate" />
  <item type="id" name="decelerateAndComplete" />
  <item type="id" name="decor_content_parent" />
  <item type="id" name="decoration_heart" />
  <item type="id" name="decoration_line" />
  <item type="id" name="default_activity_button" />
  <item type="id" name="delete_btn" />
  <item type="id" name="deltaRelative" />
  <item type="id" name="demote_common_words" />
  <item type="id" name="demote_rfc822_hostnames" />
  <item type="id" name="dependency_ordering" />
  <item type="id" name="desc" />
  <item type="id" name="design_bottom_sheet" />
  <item type="id" name="design_menu_item_action_area" />
  <item type="id" name="design_menu_item_action_area_stub" />
  <item type="id" name="design_menu_item_text" />
  <item type="id" name="design_navigation_view" />
  <item type="id" name="details" />
  <item type="id" name="dialog_button" />
  <item type="id" name="dialog_true_tv" />
  <item type="id" name="dimensions" />
  <item type="id" name="direct" />
  <item type="id" name="disableHome" />
  <item type="id" name="disablePostScroll" />
  <item type="id" name="disableScroll" />
  <item type="id" name="discussion_name" />
  <item type="id" name="disjoint" />
  <item type="id" name="display_always" />
  <item type="id" name="divider" />
  <item type="id" name="divider_line" />
  <item type="id" name="done" />
  <item type="id" name="done_cancel_bar" />
  <item type="id" name="downloadProgressBackground" />
  <item type="id" name="downloadProgressForeground" />
  <item type="id" name="downloadProgressText" />
  <item type="id" name="dragDown" />
  <item type="id" name="dragEnd" />
  <item type="id" name="dragLeft" />
  <item type="id" name="dragRight" />
  <item type="id" name="dragStart" />
  <item type="id" name="dragUp" />
  <item type="id" name="drawable" />
  <item type="id" name="dropdown_editable" />
  <item type="id" name="dropdown_menu" />
  <item type="id" name="dropdown_noneditable" />
  <item type="id" name="dt_add_photo" />
  <item type="id" name="dt_background" />
  <item type="id" name="dt_cancel" />
  <item type="id" name="dt_confirm" />
  <item type="id" name="dt_content" />
  <item type="id" name="dt_custom" />
  <item type="id" name="dt_female_bg" />
  <item type="id" name="dt_gift_container" />
  <item type="id" name="dt_gift_count" />
  <item type="id" name="dt_gift_state" />
  <item type="id" name="dt_guest_tab" />
  <item type="id" name="dt_host_tab" />
  <item type="id" name="dt_male_bg" />
  <item type="id" name="dt_new_pwd_item" />
  <item type="id" name="dt_owner_level" />
  <item type="id" name="dt_phone_item" />
  <item type="id" name="dt_pwd_item" />
  <item type="id" name="dt_save" />
  <item type="id" name="dt_second_diamond_count" />
  <item type="id" name="dt_strike" />
  <item type="id" name="dt_three_diamond_count" />
  <item type="id" name="dt_unread_count" />
  <item type="id" name="dt_verify_item" />
  <item type="id" name="dtv_bg" />
  <item type="id" name="dtv_confirm" />
  <item type="id" name="dtv_quit" />
  <item type="id" name="dtv_recharge" />
  <item type="id" name="dtv_title_bg" />
  <item type="id" name="dv_onLive" />
  <item type="id" name="dv_onLive_first" />
  <item type="id" name="dv_onLive_second" />
  <item type="id" name="dv_onLive_three" />
  <item type="id" name="earnings_tv" />
  <item type="id" name="easeIn" />
  <item type="id" name="easeInOut" />
  <item type="id" name="easeOut" />
  <item type="id" name="easy_alert_dialog_layout" />
  <item type="id" name="easy_dialog_btn_divide_view" />
  <item type="id" name="easy_dialog_list_view" />
  <item type="id" name="easy_dialog_message_2" />
  <item type="id" name="easy_dialog_message_text_view" />
  <item type="id" name="easy_dialog_negative_btn" />
  <item type="id" name="easy_dialog_positive_btn" />
  <item type="id" name="easy_dialog_title_button" />
  <item type="id" name="easy_dialog_title_text_view" />
  <item type="id" name="easy_dialog_title_view" />
  <item type="id" name="easy_progress_bar" />
  <item type="id" name="easy_progress_dialog_message" />
  <item type="id" name="ed_input" />
  <item type="id" name="editTextMessage" />
  <item type="id" name="editTextMessage_disable" />
  <item type="id" name="edit_query" />
  <item type="id" name="edittext_dropdown_editable" />
  <item type="id" name="edittext_dropdown_noneditable" />
  <item type="id" name="edt_content" />
  <item type="id" name="edt_topic_content" />
  <item type="id" name="elastic" />
  <item type="id" name="email" />
  <item type="id" name="emoj_tab_view" />
  <item type="id" name="emoj_tab_view_container" />
  <item type="id" name="emoji_button" />
  <item type="id" name="emoticon_picker_view" />
  <item type="id" name="emptyBg" />
  <item type="id" name="emptyBg1" />
  <item type="id" name="end" />
  <item type="id" name="endToStart" />
  <item type="id" name="end_padder" />
  <item type="id" name="enterAlways" />
  <item type="id" name="enterAlwaysCollapsed" />
  <item type="id" name="enter_transition_view" />
  <item type="id" name="error_img" />
  <item type="id" name="error_text" />
  <item type="id" name="et_content" />
  <item type="id" name="et_content_nick" />
  <item type="id" name="et_live_title" />
  <item type="id" name="et_password" />
  <item type="id" name="et_password_again" />
  <item type="id" name="et_room_name" />
  <item type="id" name="et_room_play" />
  <item type="id" name="et_search" />
  <item type="id" name="et_search_input" />
  <item type="id" name="et_topic_title" />
  <item type="id" name="exitUntilCollapsed" />
  <item type="id" name="exit_btn" />
  <item type="id" name="expand_activities_button" />
  <item type="id" name="expanded_menu" />
  <item type="id" name="explain_image_view" />
  <item type="id" name="face_image" />
  <item type="id" name="face_name" />
  <item type="id" name="fade" />
  <item type="id" name="fill" />
  <item type="id" name="fill_horizontal" />
  <item type="id" name="fill_parent" />
  <item type="id" name="fill_vertical" />
  <item type="id" name="filled" />
  <item type="id" name="filter_iv" />
  <item type="id" name="filter_rv" />
  <item type="id" name="filter_tv" />
  <item type="id" name="find_him_layout" />
  <item type="id" name="first" />
  <item type="id" name="first_image" />
  <item type="id" name="fitCenter" />
  <item type="id"
<!-- truncated -->
</resources>
```

## res/values/strings.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Extracted from resources.arsc (20214 strings, 11473 R.* symbols mapped) -->
<resources>
  <string name="Congratulations_becoming_an_anchor">Congratulations on becoming an explor host\n</string>
  <string name="abc_action_bar_home_description">Navigate home</string>
  <string name="abc_action_bar_up_description">Navigate up</string>
  <string name="abc_action_menu_overflow_description">More options</string>
  <string name="abc_action_mode_done">Done</string>
  <string name="abc_activity_chooser_view_see_all">See all</string>
  <string name="abc_activitychooserview_choose_application">Choose an app</string>
  <string name="abc_capital_off">OFF</string>
  <string name="abc_capital_on">ON</string>
  <string name="abc_menu_alt_shortcut_label">Alt+</string>
  <string name="abc_menu_ctrl_shortcut_label">Ctrl+</string>
  <string name="abc_menu_delete_shortcut_label">delete</string>
  <string name="abc_menu_enter_shortcut_label">enter</string>
  <string name="abc_menu_function_shortcut_label">Function+</string>
  <string name="abc_menu_meta_shortcut_label">Meta+</string>
  <string name="abc_menu_shift_shortcut_label">Shift+</string>
  <string name="abc_menu_space_shortcut_label">space</string>
  <string name="abc_menu_sym_shortcut_label">Sym+</string>
  <string name="abc_prepend_shortcut_label">Menu+</string>
  <string name="abc_search_hint">Search…</string>
  <string name="abc_searchview_description_clear">Clear query</string>
  <string name="abc_searchview_description_query">Search query</string>
  <string name="abc_searchview_description_search">Search</string>
  <string name="abc_searchview_description_submit">Submit query</string>
  <string name="abc_searchview_description_voice">Voice search</string>
  <string name="abc_shareactionprovider_share_with">Share with</string>
  <string name="abc_shareactionprovider_share_with_application">Share with %s</string>
  <string name="abc_toolbar_collapse_description">Collapse</string>
  <string name="about_company_name">Time Online Information Technology Co.,Ltd</string>
  <string name="about_slogan">KIYO voice chat，very delicate voice</string>
  <string name="about_slogan_separator">KIYO</string>
  <string name="about_version_name">Version %s</string>
  <string name="above_text">Above</string>
  <string name="acc_block_success">Successfully banned</string>
  <string name="access_users_home_pager">Visit homepage</string>
  <string name="account_number_must_than_12_byte">Account length is greater than 12 digits</string>
  <string name="account_text">account number:</string>
  <string name="account_tip">Account</string>
  <string name="accumulative_division">Accumulative Division</string>
  <string name="activity_rule">Activity Rules</string>
  <string name="ad_to_personal_black_list_success">Success, he can't send you a message</string>
  <string name="add">Add</string>
  <string name="add_attention">Add following</string>
  <string name="add_beans_gold">Beans+%d</string>
  <string name="add_black_list">You have been blacklisted by the administrator</string>
  <string name="add_room_blacklist">Add to blacklist successfully</string>
  <string name="add_room_member">Join</string>
  <string name="add_room_member_pay">Whether to pay %s gold coins to become a room member</string>
  <string name="add_to_black_list">Add to blacklist list</string>
  <string name="add_to_black_list_tip">Add to blacklist? He will not be able to enter this room after joining</string>
  <string name="add_to_black_tip">Are you sure to add %s into blacklist?</string>
  <string name="add_to_personal_black_list">Add to personal blacklist</string>
  <string name="add_to_personal_black_list_has_no_chat">Are you sure to add to the blacklist? He can't send you a message after adding</string>
  <string name="add_to_personal_black_list_has_no_enter_room">Are you sure add to room blacklist?He can not enter after adding</string>
  <string name="add_to_room_black_list">Add to the room blacklist</string>
  <string name="add_to_room_black_list_success">Success, he will not be able to enter</string>
  <string name="added_to_treasure_chest">add %d coins into</string>
  <string name="admin_no_data">You have no room to manage</string>
  <string name="advanced_team">Advanced team</string>
  <string name="after_second_receive">After %d seconds to click on it</string>
  <string name="agency_title">Agency data</string>
  <string name="agent">Agency</string>
  <string name="agree">Agree</string>
  <string name="agreement_and_tips">&amp;</string>
  <string name="agreement_start_tips">By signing up, you agree to our</string>
  <string name="ait_me">Me </string>
  <string name="album">Album</string>
  <string name="album_empty">This guy is lazy and hasn't uploaded photos yet!</string>
  <string name="all_country">ALL</string>
  <string name="all_friends">All friends</string>
  <string name="all_in_the_room">All In The Room</string>
  <string name="all_micro">All mic</string>
  <string name="all_micro_select">All</string>
  <string name="all_room">All Room User</string>
  <string name="all_user">All</string>
  <string name="already_live_current_room">You have started broadcasting this type of live room.</string>
  <string name="already_live_should_close_check_result">You currently have a audio room is broadcasting. Are you sure you want to close the audio room and start the video room?</string>
  <string name="already_on_blacklist">This user has turned on friend verification and only friends can send message.</string>
  <string name="already_owned">Received</string>
  <string name="already_received">Already received</string>
  <string name="am">AM </string>
  <string name="anchor_not_started">The host you like hasn’t been broadcast live yet,\n go see other host first</string>
  <string name="anchor_record">Host salary</string>
  <string name="anchor_reject_connect_line">Host does not accept guest living</string>
  <string name="anchor_switch_background_tips">Host will come back soon</string>
  <string name="and_give_it_to">and give it to</string>
  <string name="androidx_startup">androidx.startup</string>
  <string name="any_question_about_recharge">Any question about recharge?</string>
  <string name="app_error_will_exit">Sorry, the program is error and will close.</string>
  <string name="app_name">Kiyo</string>
  <string name="app_update_btn">Go to update</string>
  <string name="app_update_remind">Detected if the latest version is updated</string>
  <string name="app_user_agreement">Sign in to agree 《KIYO Agreement》</string>
  <string name="appbar_scrolling_view_behavior">com.google.android.material.appbar.AppBarLayout$ScrollingViewBehavior</string>
  <string name="apply_connecting_audio">Applying</string>
  <string name="apply_connecting_micro">%s is applying</string>
  <string name="approved">Approved</string>
  <string name="ask_again">Please give the necessary permissions to make the program work.</string>
  <string name="ask_camera">Please give the app album permission so that it can be used normally.</string>
  <string name="at_user_send_error">The chat area is closed and the feature is not available</string>
  <string name="at_user_text">&lt;font color=#28FFC4&gt;%s &lt;/font&gt;</string>
  <string name="attention">Follow</string>
  <string name="attention_fail">Following failed</string>
  <string name="attention_success_tip">Follow success</string>
  <string name="attention_you">Followed you</string>
  <string name="auction_again">Initiate an auction</string>
  <string name="auction_cannot_less_start_price">Your price cannot be less than the minimum starting price</string>
  <string name="auction_current_highest_price">Current highest bid price</string>
  <string name="auction_has_give_price">You have already bid</string>
  <string name="auction_need_give_price">You also need to bid</string>
  <string name="auction_no_desc">No auction description</string>
  <string name="auction_over_highest_price">To exceed the maximum bid price</string>
  <string name="auction_price_too_low">Your price cannot be less than the current maximum price</string>
  <string name="auction_settings">Current round of auction settings</string>
  <string name="auction_start">Start bidding</string>
  <string name="auction_start_price">Starting price:</string>
  <string name="auction_start_price_current">Current starting price</string>
  <string name="audio_micro_left_state_tip">Offline</string>
  <string name="audio_minimize_open_live_preview_tips">Do you want to exit the current room and enter the live page?</string>
  <string name="automatically_connect">Automatically Connect</string>
  <string name="avatar">Avatar</string>
  <string name="avatar_error">Error, please try again</string>
  <string name="back_to_homepage">Back to home</string>
  <string name="balloon">Balloon</string>
  <string name="ban_dialog_details">Ban details:</string>
  <string name="ban_dialog_reason">Ban reason:</string>
  <string name="ban_dialog_time">Ban time:</string>
  <string name="ban_dialog_type">Ban type:</string>
  <string name="ban_item_black">Black-screen/No show</string>
  <string name="ban_item_inviter">Inviter</string>
  <string name="ban_item_other">Other reason</string>
  <string name="ban_item_personal">Personal abuse</string>
  <string name="ban_item_politically">Politically sensitive issue</string>
  <string name="ban_item_sexual">Sexual harassment</string>
  <string name="ban_user_item_abuse">Abuse</string>
  <string name="ban_user_item_defraud">Defraud</string>
  <string name="ban_user_item_delay_salary">Delay salary</string>
  <string name="ban_user_item_harass">Harass</string>
  <string name="ban_user_item_illegal_recharge">Illegal recharge</string>
  <string name="ban_user_item_multiple_account">Multiple account</string>
  <string name="ban_user_item_porn">Porn</string>
  <string name="ban_user_item_refund">Refund</string>
  <string name="ban_user_item_take_user_away">Take user away</string>
  <string name="ban_user_item_troublemaker">Troublemaker</string>
  <string name="banner_cp_up_mic">&lt;font color=#F7FF17&gt;%1s&lt;/font&gt; and &lt;font color=#F7FF17&gt;%2s&lt;/font &gt;have entered as a pair</string>
  <string name="banner_pk">&lt;font color=#F7FF17&gt;%s&lt;/font&gt;won in PK by received</string>
  <string name="barrage_more_than_max">The current barrage text length %1d has exceeded the maximum 40 limit</string>
  <string name="barrage_not_support_ait_msg">Barrage does not support @ message</string>
  <string name="basic_information">Basic information</string>
  <string name="batter">Hit</string>
  <string name="beauty_big_eyes">Big eyes</string>
  <string name="beauty_dawn">Dawn</string>
  <string name="beauty_elegant">Cool</string>
  <string name="beauty_face_lift">Thin face</string>
  <string name="beauty_filter">Filter</string>
  <string name="beauty_matte">Blush</string>
  <string name="beauty_microdermabrasion">Buffing</string>
  <string name="beauty_midsummer">Midsummer</string>
  <string name="beauty_natural">Natural</string>
  <string name="beauty_orign">Orign</string>
  <string name="beauty_oxygen">Oxygen</string>
  <string name="beauty_refreshing">Fresh</string>
  <string name="beauty_shimmer">Shimmer</string>
  <string name="beauty_sticker">Sticker</string>
  <string name="beauty_vitality">Vitality</string>
  <string name="beauty_warm_air">Warm</string>
  <string name="beauty_whitening">Whitering</string>
  <string name="become_couple_rule_content">Send or receive the gift “Blue ring”,you both can become CP</string>
  <string name="become_cp_title">How to become CP</string>
  <string name="become_vip">Become VIP</string>
  <string name="becoming_an_explorer">%s is the explorer</string>
  <string name="behind">Behind</string>
  <string name="benefactor">benefactor:</string>
  <string name="bill_charge">Recharge record</string>
  <string name="bill_charge_record">Recharge record</string>
  <string name="bill_details">Payment Details</string>
  <string name="bill_dress_record">Mall payout</string>
  <string name="bill_expenditure">expenditure: %s</string>
  <string name="bill_expenses_gift">Spending Gift</string>
  <string name="bill_game_record">Game record</string>
  <string name="bill_gift_expend">Expense gift record</string>
  <string name="bill_gift_income">Income gift record</string>
  <string name="bill_income_gift">Incoming Gift</string>
  <string name="bill_invite_record">Invitation record</string>
  <string name="bill_no_data_text">You don't have any bill recorded</string>
  <string name="bill_red">Invitation record</string>
  <string name="bill_title">Bill</string>
  <string name="bill_type_agent_lucky_gift">Lucky gift</string>
  <string name="bill_type_agent_recharge">Agent recharge</string>
  <string name="bill_type_all">All</string>
  <string name="bill_type_official">Official</string>
  <string name="bill_type_rebate">Rebate</string>
  <string name="bill_type_recharge">Recharge</string>
  <string name="bill_type_rewards">Event Rewards</string>
  <string name="bill_withdraw">Withdrawal record</string>
  <string name="bind_complete">Confirm</string>
  <string name="bind_ed">Bound</string>
  <string name="bind_facebook_msg">KIYO wants to log in using Facebook.com</string>
  <string name="bind_google_msg">KIYO wants to log in using Google.com</string>
  <string name="bind_phone">Binding mobile number</string>
  <string name="bind_phone_fail">Binding phone failed!</string>
  <string name="bind_phone_tip">After you bind your phone number, you can log in with your phone number.</string>
  <string name="bind_phone_tips">Please bind your phone number first.</string>
  <string name="bind_state">Binding result</string>
  <string name="bind_success">Binding success</string>
  <string name="bind_third_part_tips">This will allow APP and websites to share your information</string>
  <string name="birthday">Birthday</string>
  <string name="birthday_empty_tip">Birthdate cannot be empty!</string>
  <string name="black_delete">Delete</string>
  <string name="black_list">Blacklist</string>
  <string name="black_list_count">Blacklist %d users</string>
  <string name="black_list_not_set">No blacklist is set yet</string>
  <string name="black_list_remove_tip">Remove the blacklist?</string>
  <string name="black_operate_success">Successful operation</string>
  <string name="black_people">Add to blacklist</string>
  <string name="black_renewal_success">Success!</string>
  <string name="black_will">Will it</string>
  <string name="blacklist_room">You’re now on blacklist %s</string>
  <string name="blacklist_room_tips">He will not be able to join this room after being blacklist</string>
  <string name="blocked_small_gifts_effects"> Special effects for small gifts in this room have been blocked</string>
  <string name="bonus_info">Divide into details</string>
  <string name="bonus_no_data">You haven't got a recharge score yet.</string>
  <string name="bonus_title">My share reward</string>
  <string name="bottom_sheet_behavior">com.google.android.material.bottomsheet.BottomSheetBehavior</string>
  <string name="bottomsheet_action_expand_halfway">Expand halfway</string>
  <string name="brac_left">(</string>
  <string name="brac_right">)</string>
  <string name="broadcast_content_no_null">Broadcast content cannot be empty！</string>
  <string name="broadcast_must_on_mic_tip">Please take a mic first</string>
  <string name="broadcast_period">The broadcast transmission interval is 60 seconds, please wait a moment.</string>
  <string name="broadcast_send_broadcast">Successfully sent</string>
  <string name="brvah_load_end">No more data</string>
  <string name="brvah_load_failed">load more failed</string>
  <string name="brvah_loading">Loading…</string>
  <string name="buy">Purchase</string>
  <string name="buy_for_myself">Buy</string>
  <string name="buy_mail_item">Confirm to spend %s coins to buy %s (%s days)?</string>
  <string name="buy_room_pwd">Purchase the room lock?</string>
  <string name="buy_success">Purchase success</string>
  <string name="camera_flip">Switch camera</string>
  <string name="camera_init_error">Sorry, failed to initialize the camera</string>
  <string name="camera_lian_mic">Guest live</string>
  <string name="can_not_link_to_micro">Unopened Apply</string>
  <string name="can_not_up_lock_mic">not switchable locked mic</string>
  <string name="cancel">Cancel</string>
  <string name="cancel_apply">Cancel</string>
  <string name="cancel_attention_fail">unfollow failed</string>
  <string name="cancel_attention_success">Unfollow success</string>
  <string name="cancel_attention_tip">Unfollowing will no longer be a friend relationship，Confirm to unfollow？</string>
  <string name="cancel_back_list">Cancel Backlist</string>
  <string name="cancel_black">Cancel Blacklist</string>
  <string name="cancel_register">Are you sure want to cancel the registeration?</string>
  <string name="cancel_room_admin_member">Unset administrator successfully</string>
  <string name="cancel_sort_mic">Cancel sort mic</string>
  <string name="cancel_team_admin">Unset administrator</string>
  <string name="cannot_record_close_room">Currently unable to record in the room, whether to close the room？</string>
  <string name="capture_video_size_in_kb">Video file size is: %1$dKB,</string>
  <string name="capture_video_size_in_mb">Video file size is: %1$.2fMB,</string>
  <string name="car">Ride</string>
  <string name="car_level_title">Level %s</string>
  <string name="change_bind_phone">Change mobile number</string>
  <string name="change_bind_phone_fail">Unloading the phone failed!</string>
  <string name="change_cover">charge cover</string>
  <string name="change_the_phone_number">Change the phone number</string>
  <string name="changed_multi_seats_count_tips">Sure to change to %d seats? You can not change back again in this live broadcast if you changed it.</string>
  <string name="changed_phone">Successfully changed the phone</string>
  <string name="changed_photo_tip">Click to change or delete photo. Drag photo to change order.</string>
  <string name="character_counter_content_description">Characters entered %1$d of %2$d</string>
  <string name="character_counter_overflowed_content_description">Character limit exceeded %1$d of %2$d</string>
  <string name="character_counter_pattern">%1$d/%2$d</string>
  <string name="charge">Recharge</string>
  <string name="charge_add_symbol">Top up&gt;&gt;</string>
  <string name="charge_cd_code">Redemption Code Recharge</string>
  <string name="charge_failed_tip">Initiating recharge failed</string>
  <string name="charge_gold">%.1f</string>
  <string name="charge_sure">Confirm recharge</string>
  <string name="charge_sure_to_customer">If you encounter any problems during recharge, you can contact the official customer service by clicking here.</string>
  <string name="charge_tips">Please select the amount of recharge</string>
  <string name="charge_user_name">Account number: %s</string>
  <string name="charge_warning">First top up bonus 20Gold coin</string>
  <string name="charm">Charm</string>
  <string name="charm_join">Join</string>
  <string name="charm_list">Charm</string>
  <string name="charm_rank">Charm Rankings</string>
  <string name="charm_value_pk">Receive gifts pk</string>
  <string name="charm_value_pk_result">Receive gifts pk result：%d</string>
  <string name="chat_hall_join_fail">Failed to enter chat room, please try again</string>
  <string name="chat_now">Chat Now</string>
  <string name="chat_room">Chat</string>
  <string name="chat_setting">Chat information</string>
  <string name="check_image_error">The picture review failed,please upload another picture.</string>
  <string name="check_in">Check in</string>
  <string name="check_invitation_code">Successful binding to the Inviter</string>
  <string name="chip_text">Chip text</string>
  <string name="choice_avatar">Choose avatar</string>
  <string name="choice_birthday">Choose your birthday</string>
  <string name="choice_gender">Choose gender</string>
  <string name="choice_withdraw_amount">Please select the withdrawal amount</string>
  <string name="choose">Choose</string>
  <string name="choose_from_photo_album">Choose from a mobile photo album</string>
  <string name="classic_1">Classic 1</string>
  <string name="classic_2">Classic 2</string>
  <string name="classic_3">Classic 3</string>
  <string name="clear_empty">Empty</string>
  <string name="clear_micro_charm">Are you sure clear the Charisma?</string>
  <string name="clear_room_charm">Reset Charisma</string>
  <string name="clear_text_end_icon_content_description">Clear text</string>
  <string name="clear_watch_history_tips">Are you sure to clear all viewing history?</string>
  <string name="clear_watch_live_history">Clear</string>
  <string name="click_back_room">Tap to enter room</string>
  <string name="click_or_pull_refresh">Click or drop down to try to refresh</string>
  <string name="click_screen_reload">Click to refresh</string>
  <string name="click_set">Click to set</string>
  <string name="click_test_drive">Click test drive</string>
  <string name="click_to_go_to_the_crowd">Coins, go to view!</string>
  <string name="click_use">Click to use</string>
  <string name="close">Close</string>
  <string name="close_anim">Close Effect</string>
  <string name="close_big_battle">Close big battle</string>
  <string name="close_room_effect">OFF</string>
  <string name="close_text">Close</string>
  <string name="closed_the_chat_room"> Closed the chat in the room</string>
  <string name="cloth">Paper</string>
  <string name="coins">Coins</string>
  <string name="coins_back_in_lucky_gift_event">coins back in lucky gift event</string>
  <string name="com_accountkit_account_verified">Account verified!</string>
  <string name="com_accountkit_button_begin">Begin</string>
  <string name="com_accountkit_button_cancel">Cancel</string>
  <string name="com_accountkit_button_confirm">Confirm</string>
  <string name="com_accountkit_button_continue">Continue</string>
  <string name="com_accountkit_button_edit">EDIT</string>
  <string name="com_accountkit_button_log_in">Log In</string>
  <string name="com_accountkit_button_next">Next</string>
  <string name="com_accountkit_button_ok">OK</string>
  <string name="com_accountkit_button_resend_code_countdown">Resend code to SMS in %1$d</string>
  <string name="com_accountkit_button_resend_code_in">Send SMS Again in %1$d</string>
  <string name="com_accountkit_button_resend_sms">Send SMS Again</string>
  <string name="com_accountkit_button_resend_sms_code">Resend SMS code</string>
  <string name="com_accountkit_button_resend_whatsapp">Resend code to WhatsApp</string>
  <string name="com_accountkit_button_send">Send</string>
  <string name="com_accountkit_button_send_code_in_call">Get a Call</string>
  <string name="com_accountkit_button_send_code_in_fb">Get a Code on Facebook</string>
  <string name="com_accountkit_button_send_code_in_fb_details">Code will arrive as a Facebook notification</string>
  <string name="com_accountkit_button_send_code_in_sms">Get an SMS Code</string>
  <string name="com_accountkit_button_send_code_in_sms_details">Get a text message with your code.</string>
  <string name="com_accountkit_button_send_code_in_whatsapp">Get a WhatsApp Code</string>
  <string name="com_accountkit_button_send_code_in_whatsapp_details">Get a message sent to WhatsApp with your code.</string>
  <string name="com_accountkit_button_send_code_through_fb">Get Code on Facebook</string>
  <string name="com_accountkit_button_send_code_through_fb_details">It will arrive as a Facebook notification</string>
  <string name="com_accountkit_button_start">Start</string>
  <string name="com_accountkit_button_start_over">Try Again</string>
  <string name="com_accountkit_button_submit">Submit</string>
  <string name="com_accountkit_button_use_sms">Use SMS</string>
  <string name="com_accountkit_button_use_whatsapp_icon">Use ◯</string>
  <string name="com_accountkit_check_email">Open your Email</string>
  <string name="com_accountkit_code_change_number">Change Number</string>
  <string name="com_accountkit_code_phonenumber_and_change">%1$s. Change Number</string>
  <string name="com_accountkit_code_sent_to">Verify your mobile number %1$s</string>
  <string name="com_accountkit_code_sent_to_verify">Verify your mobile number</string>
  <string name="com_accountkit_confirmation_code_agreement">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt; and &lt;a href=%4$s&gt;cookie use&lt;/a&gt;.</string>
  <string name="com_accountkit_confirmation_code_agreement_app_privacy_policy">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt;, &lt;a href=%4$s&gt;cookie use&lt;/a&gt; and the &lt;a href=%5$s&gt;Privacy Policy&lt;/a&gt; of %6$s.</string>
  <string name="com_accountkit_confirmation_code_agreement_app_privacy_policy_and_terms">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt;, &lt;a href=%4$s&gt;cookie use&lt;/a&gt; and the &lt;a href=%5$s&gt;Privacy Policy&lt;/a&gt; and &lt;a href=%6$s&gt;Terms of Service&lt;/a&gt; of %7$s.</string>
  <string name="com_accountkit_confirmation_code_agreement_app_privacy_policy_and_terms_instant_verification">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt;, &lt;a href=%4$s&gt;cookie use&lt;/a&gt; and the &lt;a href=%5$s&gt;Privacy Policy&lt;/a&gt; and &lt;a href=%6$s&gt;Terms of Service&lt;/a&gt; of %7$s. &lt;a href=%8$s&gt;Learn more&lt;/a&gt; about how your account was verified.</string>
  <string name="com_accountkit_confirmation_code_agreement_app_privacy_policy_instant_verification">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt;, &lt;a href=%4$s&gt;cookie use&lt;/a&gt; and the &lt;a href=%5$s&gt;Privacy Policy&lt;/a&gt; of %6$s. &lt;a href=%7$s&gt;Learn more&lt;/a&gt; about how your account was verified.</string>
  <string name="com_accountkit_confirmation_code_agreement_instant_verification">Tap %1$s to accept Facebook's &lt;a href=%2$s&gt;Terms&lt;/a&gt;, &lt;a href=%3$s&gt;Data Policy&lt;/a&gt; and &lt;a href=%4$s&gt;cookie use&lt;/a&gt;. &lt;a href=%5$s&gt;Learn more&lt;/a&gt; about how your account was verified.</string>
  <string name="com_accountkit_confirmation_code_text">I didn't get a code</string>
  <string name="com_accountkit_confirmation_code_title">Enter your code</string>
  <string name="com_accountkit_email_invalid">This email is incorrect. Please try again.</string>
  <string name="com_accountkit_email_loading_title">Verifying your email address …</string>
  <string name="com_accountkit_email_login_retry_title">Confirm your email</string>
  <string name="com_accountkit_email_login_text">Tap %1$s to get an email confirmation from Account Kit by Facebook to help you use %2$s. You don't need a Facebook account to use it. &lt;a href=%3$s&gt;Learn how Facebook uses your info&lt;/a&gt;.</string>
  <string name="com_accountkit_email_login_title">Enter your email address</string>
  <string name="com_accountkit_email_not_received">Resend Email</string>
  <string name="com_accountkit_email_verify_title">Open the email and confirm your email address</string>
  <string name="com_accountkit_enter_code_sent_to">Enter the code that was sent to %1$s</string>
  <string name="com_accountkit_error_title">A system issue occurred. Please try again.</string>
  <string name="com_accountkit_facebook_code_entry_title">Enter your code from Facebook</string>
  <string name="com_accountkit_logging_in">Logging in…</string>
  <string name="com_accountkit_other_ways_to_get_code">Other ways to get code:</string>
  <string name="com_accountkit_phone_error_title">Please enter a valid mobile number.</string>
  <string name="com_accountkit_phone_loading_title">Verifying your number…</string>
  <string name="com_accountkit_phone_login_retry_title">Confirm your mobile number</string>
  <string name="com_accountkit_phone_login_text">Tap %1$s to verify your account with Account Kit powered by Facebook. You don’t need a Facebook account to use Account Kit. An SMS may be sent to verify your number. Message and data rates may apply. &lt;a href=%2$s&gt;Learn how Facebook uses your info&lt;/a&gt;.</string>
  <string name="com_accountkit_phone_login_title">Enter your mobile number</string>
  <string name="com_accountkit_phone_sending_code_on_fb_title">Sending code on Facebook…</string>
  <string name="com_accountkit_phone_update_title">Enter your new mobile number</string>
  <string name="com_accountkit_phone_whatsapp_login_text">%1$s uses Account Kit, a Facebook technology, to help you sign in. You don't need a Facebook account. Message and data rates may apply. &lt;a href=%2$s&gt;Learn how Facebook uses your info&lt;/a&gt;.</string>
  <string name="com_accountkit_resend_check">Check your SMS inbox</string>
  <string name="com_accountkit_resend_check_enter_code">Enter Code</string>
  <string name="com_accountkit_resend_check_sms">Check your SMS inbox</string>
  <string name="com_accountkit_resend_check_whatsapp">Check your WhatsApp messages</string>
  <string name="com_accountkit_resend_email_text">Send New Email</string>
  <string name="com_accountkit_resend_switch_sms">Get an SMS code</string>
  <string name="com_accountkit_resend_switch_sms_detail">Get a text message with your code.</string>
  <string name="com_accountkit_resend_switch_whatsapp">Get a WhatsApp code</string>
  <string name="com_accountkit_resend_switch_whatsapp_detail">Get a message sent to WhatsApp with your code.</string>
  <string name="com_accountkit_resend_title">If you haven't gotten a code:</string>
  <string name="com_accountkit_return_title">Taking you back to %1$s…</string>
  <string name="com_accountkit_sent_title">Sent!</string>
  <string name="com_accountkit_success_title">Verified!</string>
  <string name="com_accountkit_toolbar_title">Log Into %1$s</string>
  <string name="com_accountkit_verify_confirmation_code_title">We couldn't verify your code.\nPlease try again.</string>
  <string name="com_accountkit_verify_confirmation_code_title_colon">We couldn't verify your code.\nPlease try again:</string>
  <string name="com_accountkit_verify_title">Verifying your code…</string>
  <string name="com_facebook_device_auth_instructions">Visit &lt;b&gt;facebook.com/device&lt;/b&gt; and enter the code shown above.</string>
  <string name="com_facebook_image_download_unknown_error">Unexpected error while downloading an image.</string>
  <string name="com_facebook_internet_permission_error_message">WebView login requires INTERNET permission</string>
  <string name="com_facebook_internet_permission_error_title">AndroidManifest Error</string>
  <string name="com_facebook_like_button_liked">Liked</string>
  <string name="com_facebook_like_button_not_liked">Like</string>
  <string name="com_facebook_loading">Loading…</string>
  <string name="com_facebook_loginview_cancel_action">Cancel</string>
  <string name="com_facebook_loginview_log_in_button">Log in</string>
  <string name="com_facebook_loginview_log_in_button_continue">Continue with Facebook</string>
  <string name="com_facebook_loginview_log_in_button_long">Log in with Facebook</string>
  <string name="com_facebook_loginview_log_out_action">Log out</string>
  <string name="com_facebook_loginview_log_out_button">Log out</string>
  <string name="com_facebook_loginview_logged_in_as">Logged in as: %1$s</string>
  <string name="com_facebook_loginview_logged_in_using_facebook">Logged in using Facebook</string>
  <string name="com_facebook_send_button_text">Send</string>
  <string name="com_facebook_share_button_text">Share</string>
  <string name="com_facebook_smart_device_instructions">To connect your account, open the Facebook app on your mobile device and check for notifications.</string>
  <string name="com_facebook_smart_device_instructions_or">- OR -</string>
  <string name="com_facebook_smart_login_confirmation_cancel">Not you?</string>
  <string name="com_facebook_smart_login_confirmation_continue_as">Continue as %1$s</string>
  <string name="com_facebook_smart_login_confirmation_title">Confirm Login</string>
  <string name="com_facebook_tooltip_default">You're in control - choose what info you want to share with apps.</string>
  <string name="come_msg_tip_car">Come in %s</string>
  <string name="come_msg_tip_not_car">Coming</string>
  <string name="coming_soon_link_to_micro_with_broadcast">You are connecting with the host</string>
  <string name="common_cancel">Cancel</string>
  <string name="common_google_play_services_enable_button">Enable</string>
  <string name="common_google_play_services_enable_text">%1$s won't work unless you enable Google Play services.</string>
  <string name="common_google_play_services_enable_title">Enable Google Play services</string>
  <string name="common_google_play_services_install_button">Install</string>
  <string name="common_google_play_services_install_text">%1$s won't run without Google Play services, which are missing from your device.</string>
  <string name="common_google_play_services_install_title">Get Google Play services</string>
  <string name="common_google_play_services_notification_channel_name">Google Play services availability</string>
  <string name="common_google_play_services_notification_ticker">Google Play services error</string>
  <string name="common_google_play_services_unknown_issue">%1$s is having trouble with Google Play services. Please try again.</string>
  <string name="common_google_play_services_unsupported_text">%1$s won't run without Google Play services, which are not supported by your device.</string>
  <string name="common_google_play_services_update_button">Update</string>
  <string name="common_google_play_services_update_text">%1$s won't run unless you update Google Play services.</string>
  <string name="common_google_play_services_update_title">Update Google Play services</string>
  <string name="common_google_play_services_updating_text">%1$s won't run without Google Play services, which are currently updating.</string>
  <string name="common_google_play_services_wear_update_text">New version of Google Play services needed. It will update itself shortly.</string>
  <string name="common_open_on_phone">Open on phone</string>
  <string name="common_share_cancel">cancel share</string>
  <string name="common_share_desc">KIYO Voice dating match CP，we have whatever you want。</string>
  <string name="common_share_failed">share failed, try again</string>
  <string name="common_share_success">share success</string>
  <string name="common_share_title">KIYO, Voice dating</string>
  <string name="common_signin_button_text">Sign in</string>
  <string name="common_signin_button_text_long">Sign in with Google</string>
  <string name="complemented">complemented</string>
  <string name="complete">Completed</string>
  <string name="complete_info_failed_tip">Completion information failed, please try again later!</string>
  <string name="complete_loading">Complete loading</string>
  <string name="complete_user_info">complete information</string>
  <string name="complimentary_car">Give a car</string>
  <string name="complimentary_head_wear">Gift headdress</string>
  <string name="confirm">Confirm</string>
  <string name="confirm_at_once">Confirm</string>
  <string name="confirm_password">Enter your password again</string>
  <string name="confirm_password_fail">Password different</string>
  <string name="confirm_room_ticket">Confirm</string>
  <string name="confirm_stop_pk">Exiting the PK game early will be judged as a failure. Are you sure to exit?</string>
  <string name="confirm_to_cancel_pk">Are you sure want to cancel the pk match?</string>
  <string name="confirm_to_delete_user_photo_tips">Are you sure you want to delete the selected photos?</string>
  <string name="confirm_to_verify">to verify</string>
  <string name="congratulations">Congratulations！</string>
  <string name="congratulations_becoming_an_explorer">Congratulations on becoming an explorer</string>
  <string name="congratulations_on_get">Congratulations on getting</string>
  <string name="congratulations_on_getting">congratulations to get\n%d times coins back.</string>
  <string name="congratulations_to_the_anchor">Congratulations the host：</string>
  <string name="congratulations_you">Congratulations</string>
  <string name="connect">Connect</string>
  <string name="connect_error_quit">Connection failed</string>
  <string name="connect_to_anchor">Guest living</string>
  <string name="connect_to_anchor_can_not_skip">Cannot jump to the room when connecting with the host</string>
  <string name="connect_vedio_device_fail">Unable to connect to video device, please try again later</string>
  <string name="connecting">Connecting…</string>
  <string name="connecting_live">is Living</string>
  <string name="constellation">Constellation</string>
  <string name="consume_failue">Consumption fails because it is not its own good</string>
  <string name="contact_selector">Select contact</string>
  <string name="contact_us_content_ar">Arabic:</string>
  <string name="contact_us_content_en">English:</string>
  <string name="contact_us_tip">Please kindly contact us via Whatsapp</string>
  <string name="continue_to">continue_to</string>
  <string name="continue_to_buy">Rebuy</string>
  <string name="contribute_text">Contribution list</string>
  <string name="contribution_list">Contribution list</string>
  <string name="contribution_list_text">Room contribution list</string>
  <string name="copy_has_blank">Copy</string>
  <string name="copy_toast_msg">Link copied to clipboard</string>
  <string name="count_down_day"> %sD </string>
  <string name="count_down_hour">%sH </string>
  <string name="count_down_minute">%sM </string>
  <string name="count_down_second">%sS </string>
  <string name="country_area">Country/Region</string>
  <string name="country_area_">Country/Region:</string>
  <string name="country_set_tip">Please select your country or region, if you need to modify</string>
  <string name="country_update_fail">your edit have reach the limits,modify again in %s days</string>
  <string name="country_update_tip">Are you sure you want to edit country or territory information? can be modify once in 15 days</string>
  <string name="couple_list_empty_tips">You don't have a CP yet, go to send gifts and bind it.</string>
  <string name="cp_cancel">unbind</string>
  <string name="cp_list">CP List</string>
  <string name="cp_new">Newest</string>
  <string name="cp_title">CP Rank</string>
  <string name="create">Create</string>
  <string name="create_advanced_team">Create an advanced group</string>
  <string name="create_lucky_bag_tips">Start Room Lucky Bag</string>
  <string name="create_my_room">Create my room</string>
  <string name="create_my_room_tips">Hurry to create your own room.</string>
  <string name="create_team">Create group</string>
  <string name="create_team_failed">Creation failed</string>
  <string name="create_team_success">Created successfully</string>
  <string name="create_text">Create</string>
  <string name="created">Created</string>
  <string name="crop">Crop</string>
  <string name="crop__cancel">CANCEL</string>
  <string name="crop__done">DONE</string>
  <string name="crop__pick_error">No image sources available</string>
  <string name="crop__saving">Saving picture…</string>
  <string name="crop__wait">Please wait…</string>
  <string name="crowded_down">You have been put down</string>
  <string name="currency_return_notice">Coins back：</string>
  <string name="current_apply_count">Apply:%d</string>
  <string name="current_free_mic_mode">Current is on free mic mode，you can click the up mic freely</string>
  <string name="current_headlines_first">Top 1</string>
  <string name="current_in_link_during_can_not_open_pk">Connecting to the microphone, operation failed</string>
  <string name="current_in_pk_during_can_not_open_link">Sorry,because it is currently in pk,the linking microphone function cannot be used !</string>
  <string name="current_in_pk_during_can_not_open_ticket">Currently in pk ,the room charging mode cannot be turned on!</string>
  <string name="current_in_ticket_during_can_not_open_pk">Locking the room, operation failed</string>
  <string name="current_no_gift_record">There are no gift records yet.</string>
  <string name="current_up_micro_mode_free">Current is freely on up mic mode</string>
  <string name="current_up_micro_mode_non_free">Current is up mic mode non free</string>
  <string name="current_user_down_mic">The user is not on the mic and you cannot give gifts</string>
  <string name="custom_back_image">Customize</string>
  <string name="custom_back_image_title">Customize theme</string>
  <string name="custom_invite_enter_room_title">Invite you to the host's room</string>
  <string name="custom_msg">Custom message</string>
  <string name="daily">Daily</string>
  <string name="daily_check_in">Daily check in</string>
  <string name="dance">Dance</string>
  <string name="data_error">Error getting data, please click retry</string>
  <string name="data_exception">Data error</string>
  <string name="date_choice">Choose date</string>
  <string name="day_1">One day</string>
  <string name="def">Default</string>
  <string name="default_content">Title</string>
  <string name="default_seats">8 seats</string>
  <string name="default_web_client_id">32364960902-97g5lsg0bsl4psdt588mft0tvrkqt1m5.apps.googleusercontent.com</string>
  <string name="del_distinguish_guest_hint">Are you sure want to delete the room member ?</string>
  <string name="del_room_admin">Do you want to delete the room administrator?</string>
  <string name="del_room_admin_member">Delete member successfully</string>
  <string name="del_room_member">Do you want to delete the room member?</string>
  <string name="delete_apply_msg">Do you want to delete user application message?</string>
  <string name="delete_failed">Delete failed, Error code:</string>
  <string name="delete_has_blank">Delete</string>
  <string name="delete_message">Delete the chat (Server Only)</string>
  <string name="delete_success">Delete Success</string>
  <string name="dialog_gift_avatar_list_default_value">All the guests on the mic</string>
  <string name="dialog_msg_notice">Notice</string>
  <string name="dialog_user_info_fans_number_text">Fans：%d</string>
  <string name="dialog_user_info_report_text">Report</string>
  <string name="diamond_balance">Diamond balance:</string>
  <string name="diamond_effect_desc">Diamonds can be used to exchange coins or withdraw cash</string>
  <string name="disagree">Disagree</string>
  <string name="dismiss_team">Dissolve the group</string>
  <string name="dismiss_team_failed">Dissolving group failed</string>
  <string name="dismiss_team_success">Group has been dissolved</string>
  <string name="distance_to_previous">Next rank %d</string>
  <string name="distinguish_guest_hint">You don't have VIP\n VIP is a symbol of the noble status in this room</string>
  <string name="distinguished_guest">Member</string>
  <string name="divide_today">(Divided into %s gold coins today)</string>
  <string name="divided_into_awards_tip">Inviting Friends to Register and Recharge</string>
  <string name="do_not_receive_code">Verification code not received</string>
  <string name="double_return_currency">times coins back and get</string>
  <string name="down_mic_text">leave the mic</string>
  <string name="download_pic_successful">Download successful</string>
  <string name="download_picture_fail">Image download failed</string>
  <string name="download_progress_description">%1$s（%2$s/%3$s）</string>
  <string name="download_video">Downloading video</string>
  <string name="download_video_fail">Download video failed, please try again</string>
  <string name="drag_photo_tips">Long press, drag and drop to reorder picture, and the first picture will serve as your background wall picture</string>
  <string name="dress_mall_activity_car">Activity</string>
  <string name="dress_mall_activity_headwear">Activity</string>
  <string name="dress_mall_level_car">Level car</string>
  <string name="dress_mall_level_headwear">Level headwear</string>
  <string name="dress_up_mall">Mall</string>
  <string name="dressup_success">Success!</string>
  <string name="edit">Edit</string>
  <string name="edit_greet">Edit greeting</string>
  <string name="edit_no_pic_tip">You haven't uploaded photos yet…</string>
  <string name="edit_notice_hint">Edit entry notice from here</string>
  <string name="edit_password_selectable">0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ~`!@#$^*()-_+=&gt;,.&gt;?/;:'</string>
  <string name="edit_user_info">Edit</string>
  <string name="egg_gift">%1s%2s</string>
  <string name="egg_gift_car">%1s * %2s days</string>
  <string 
<!-- truncated for upload compactness -->
</resources>
```
