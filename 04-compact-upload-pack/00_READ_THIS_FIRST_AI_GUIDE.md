# 00 — MANDATORY AI BUILD & SOURCE MAP (READ THIS FIRST!)

> **STOP — READ THIS ENTIRE FILE BEFORE WRITING ANY CODE.**
> You are working on an **existing decompiled Android application**: `com.kiyo.mobile`.
> Every file in this pack is **UI-FIRST ordered** so all real screens, layouts, labels, and colors appear in the very first lines (never hidden behind SDK strings or helper classes).
> Do **NOT** invent a generic template app, do **NOT** make up random screens or fake APIs, and do **NOT** guess what the app does.

---

## 1. Exact App Identity & Entry Points (Verified from APK)
- **Android Package / ApplicationId**: `com.kiyo.mobile`
- **App Label**: `@string/app_name`
- **Version**: `1.0.6.2` (`minSdk=23`, `targetSdk=33`)
- **Application Class**: `com.kiyo.mobile.KiyoLiveApplication`
- **Launcher Activity (Start Screen)**: `com.kiyo.mobile.ui.launch.activity.SplashActivity`
- **Declared Activities (104)**:
  - `com.facebook.accountkit.ui.AccountKitActivity`
  - `com.facebook.FacebookActivity`
  - `com.facebook.CustomTabActivity`
  - `com.kiyo.mobile.ui.RoomNotificationActivity`
  - `com.kiyo.mobile.ui.launch.activity.SplashActivity`
  - `com.soundcloud.android.crop.CropImageActivity`
  - `com.kiyo.mobile.ui.login.activity.VerificationLoginAuthActivity`
  - `com.kiyo.mobile.ui.example.verify.VerificationLoginAuthDebugActivity`
  - `com.kiyo.mobile.ui.login.activity.PasswordLoginActivity`
  - `com.kiyo.mobile.ui.search.SearchActivity`
  - `com.kiyo.mobile.ui.MainActivity`
  - `com.kiyo.mobile.ui.launch.activity.NimMiddleProcessActivity`
  - `com.kiyo.mobile.room.avroom.activity.RoomSettingsActivity`
  - `com.kiyo.mobile.room.avroom.activity.RoomSettingsByAudienceActivity`
  - `com.kiyo.mobile.room.avroom.activity.RoomManagerListActivity`
  - `com.kiyo.mobile.room.avroom.activity.AudioRoomBlackListActivity`
  - `com.kiyo.mobile.room.audio.activity.MusicPlayerListActivity`
  - `com.kiyo.mobile.room.audio.activity.ScanLocalMusicListActivity`
  - `com.kiyo.mobile.ui.login.activity.ForgetPasswordActivity`
  - `com.kiyo.mobile.ui.me.user.activity.ModifyUserInfoActivity`
  - `com.kiyo.mobile.ui.wallet.activity.WalletActivity`
  - `com.kiyo.mobile.ui.me.setting.activity.SettingActivity`
  - `com.kiyo.mobile.ui.me.setting.activity.ResetBindPhoneActivity`
  - `com.kiyo.mobile.ui.me.setting.activity.ResetPwdActivity`
  - `com.kiyo.mobile.ui.message.activity.AttentionListActivity`
- **Declared Services (25)**:
  - `com.netease.nimlib.mixpush.fcm.FCMTokenService`
  - `com.kiyo.mobile.service.FirebaseMessageService`
  - `com.netease.nimlib.service.NimService`
  - `com.netease.nimlib.service.NimService$Aux`
  - `com.netease.nimlib.job.NIMJobService`
  - `com.netease.nimlib.service.ResponseService`
  - `com.kiyo.mobile.service.DaemonService`
  - `com.onesignal.HmsMessageServiceOneSignal`
  - `com.onesignal.FCMIntentService`
  - `com.onesignal.FCMIntentJobService`
  - `com.onesignal.SyncService`
  - `com.onesignal.SyncJobService`

---

## 2. Exact Screen -> Layout -> Labels Wireframe Map (Build These Screens First!)
- `SplashActivity` -> Layout: `res/layout/activity_main_splash.xml`
- `LoginActivity` -> Layout: `res/layout/activity_login_main.xml` · Labels: ["Contact us", "Google", "Facebook", "OR", "By signing up, you agree to our"]
- `PasswordLoginActivity` -> Layout: `res/layout/activity_pwd_login.xml` · Labels: ["Please enter phone number", "Please enter password", "SMS Login", "Contact us", "Forget password", "Log in"]
- `MainActivity` -> Layout: `res/layout/activity_main.xml`
- `MusicPlayerListActivity` -> Layout: `res/layout/activity_music_player_list.xml`
- `ScanLocalMusicListActivity` -> Layout: `res/layout/activity_scan_local_music_list.xml`
- `AudioRoomBlackListActivity` -> Layout: `programmatic/compose`
- `CustomRoomBackgroundActivity` -> Layout: `res/layout/activity_custom_room_background.xml` · Labels: ["Choose your theme", "Upload", "How to upload theme", "Choose Image", "Please choose the image you wish to upload", "Upload Image"]
- `RoomLuckyBagRecordActivity` -> Layout: `programmatic/compose`
- `RoomChoosePhotoActivity` -> Layout: `programmatic/compose`
- `RoomFinishedActivity` -> Layout: `res/layout/activity_room_finished.xml` · Labels: ["-Live broadcast is over-", "+ Follow", "Visit homepage", "Close", "More recommendations"]
- `RoomInviteActivity` -> Layout: `programmatic/compose`
- `RoomManagerListActivity` -> Layout: `programmatic/compose`
- `RoomPersonalChatDialog` -> Layout: `res/layout/activity_room_chat.xml`
- `RoomPlayTipActivity` -> Layout: `res/layout/activity_room_play_tip.xml` · Labels: ["tips: The user can see this tip after entering the room", "Please enter content"]
- `RoomSelectBackgroundActivity` -> Layout: `res/layout/activity_room_seelct_background.xml` · Labels: ["Customize"]
- `RoomSettingsActivity` -> Layout: `res/layout/activity_room_setting.xml` · Labels: ["Room name", "Please set the room title", "Password", "Please set the room password", "Theme", "Cover Photo of the Room"]
- `RoomSettingsByAudienceActivity` -> Layout: `res/layout/activity_room_settings_by_audience.xml` · Labels: ["All notifications", "Lucky Gift Notification", "Gift Announcement", "Room entry information", "Including room entry barrage, room entry banner and car special effects.", "Gift special effects"]
- `RoomTopicActivity` -> Layout: `res/layout/room_topic_edit.xml` · Labels: ["Please set the room title", "Please enter a subject", "Please enter content"]
- `VideoRoomMasterFinishedActivity` -> Layout: `res/layout/activity_video_room_master_finished.xml` · Labels: ["Finish", "Live Achievements", "Live Time", "Live Income", "Live Audience", "New Fans"]
- `RoomFrameActivity` -> Layout: `res/layout/activity_room.xml`
- `DebugToolActivity` -> Layout: `res/layout/activity_debug_tool.xml` · Labels: ["Open", "lazyFragment"]
- `DebugLazyFragmentActivity` -> Layout: `res/layout/activity_debug_lazy_fragment.xml`
- `VerificationLoginAuthDebugActivity` -> Layout: `res/layout/activity_verify_login.xml` · Labels: ["Please enter phone number", "Please enter code", "Send", "Password login", "Contact us", "Log in"]
- `RankListActivity` -> Layout: `res/layout/activity_rank_contribute_list.xml` · Labels: ["Reward", "Global"]
- `NimMiddleProcessActivity` -> Layout: `programmatic/compose`
- `CompleteInfoActivity` -> Layout: `res/layout/activity_complete_info.xml` · Labels: ["Nickname", "male", "female", "Confirm"]
- `ForgetPasswordActivity` -> Layout: `res/layout/activity_forget_psw.xml` · Labels: ["Please enter phone number", "Please enter code", "Send", "Please input new password", "Enter your password again", "Reset Password"]
- `SelectCountryActivity` -> Layout: `res/layout/activity_layout_select_country.xml` · Labels: ["Search country", "Search"]
- `VerificationLoginAuthActivity` -> Layout: `res/layout/activity_verify_login.xml` · Labels: ["Please enter phone number", "Please enter code", "Send", "Password login", "Contact us", "Log in"]
- `BillsActivity` -> Layout: `res/layout/activity_bill.xml`
- `AboutActivity` -> Layout: `res/layout/activity_about.xml` · Labels: ["KIYO", "Time Online Information Technology Co.,Ltd"]
- `FeedbackActivity` -> Layout: `res/layout/activity_feedback.xml` · Labels: ["Feedback content", "Please describe your problem and situation in detail, thank you for your valuable comments..", "Submit"]
- `LanguageActivity` -> Layout: `programmatic/compose`
- `ResetBindPhoneActivity` -> Layout: `res/layout/activity_binder_phone_number.xml` · Labels: ["Please enter phone number", "Please enter code", "Send", "Confirm binding"]

---

## 3. Where Every Piece of Source Code & Configuration Lives (This Upload Pack)
Read these files **in numerical order** from this flat folder:

- `00_READ_THIS_FIRST_AI_GUIDE.md`
- `01_PROJECT_AND_MANIFEST.md`
- `02_ARCHITECTURE_API_AND_NAVIGATION.md`
- `03_RESOURCES_VALUES_AND_LAYOUTS.md`
- `04_APP_SOURCE_PART_01.java.txt`
- `04_APP_SOURCE_PART_02.java.txt`
- `04_APP_SOURCE_PART_03.java.txt`
- `04_APP_SOURCE_PART_04.java.txt`
- `04_APP_SOURCE_PART_05.java.txt`
- `04_APP_SOURCE_PART_06.java.txt`
- `04_APP_SOURCE_PART_07.java.txt`
- `04_APP_SOURCE_PART_08.java.txt`
- `05_R8_PRIORITY_LOGIC_PART_01.java.txt`
- `05_R8_PRIORITY_LOGIC_PART_02.java.txt`

### File-by-File Map:
1. **`01_PROJECT_AND_MANIFEST.md`**: Project dependencies, `gradle/libs.versions.toml`, and `AndroidManifest.xml`.
2. **`02_ARCHITECTURE_API_AND_NAVIGATION.md`**: SDK separation, Intent `NAVIGATION_MAP`, backend/WebSocket URLs, Retrofit endpoints, DTOs, Room/SQLite, SharedPreferences/MMKV, and JNI `.so` libraries.
3. **`03_RESOURCES_VALUES_AND_LAYOUTS.md`**: **Colors first -> Screen XML layouts FIRST** (with `@string/...` and `@color/...` resolved inline!) -> filtered App UI `strings.xml`.
4. **`04_APP_SOURCE_PART_01.java.txt` .. `04_APP_SOURCE_PART_XX.java.txt`**: **UI-FIRST sorted Java/Kotlin sources** (Launcher + Activities + Fragments come FIRST in Part 01!).
5. **`05_R8_PRIORITY_LOGIC_PART_*.java.txt`** *(if present)*: High-signal ProGuard/R8-renamed classes containing API URLs, Retrofit/OkHttp calls, crypto, SQL, SharedPreferences, or Activity/Fragment logic.

---

## 4. Ground-Truth Code & Layout Inventory (Must Match Your Output)
- **UI-First App Java/Kotlin Classes (1746 total, top UI classes)**:
  - `com/kiyo/mobile/ui/launch/activity/SplashActivity.java`
  - `com/kiyo/mobile/ui/login/activity/LoginActivity.java`
  - `com/kiyo/mobile/ui/login/activity/PasswordLoginActivity.java`
  - `com/kiyo/mobile/ui/MainActivity.java`
  - `com/kiyo/mobile/room/audio/activity/MusicPlayerListActivity.java`
  - `com/kiyo/mobile/room/audio/activity/ScanLocalMusicListActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/AudioRoomBlackListActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/CustomRoomBackgroundActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/redpackage/RoomLuckyBagRecordActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomChoosePhotoActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomFinishedActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomInviteActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomManagerListActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomPersonalChatDialog.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomPlayTipActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomSelectBackgroundActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomSettingsActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomSettingsByAudienceActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/RoomTopicActivity.java`
  - `com/kiyo/mobile/room/avroom/activity/VideoRoomMasterFinishedActivity.java`
  - `com/kiyo/mobile/room/RoomFrameActivity.java`
  - `com/kiyo/mobile/ui/example/DebugToolActivity.java`
  - `com/kiyo/mobile/ui/example/lazyFragment/DebugLazyFragmentActivity.java`
  - `com/kiyo/mobile/ui/example/verify/VerificationLoginAuthDebugActivity.java`
  - `com/kiyo/mobile/ui/home/activity/RankListActivity.java`
  - `com/kiyo/mobile/ui/launch/activity/NimMiddleProcessActivity.java`
  - `com/kiyo/mobile/ui/login/activity/CompleteInfoActivity.java`
  - `com/kiyo/mobile/ui/login/activity/ForgetPasswordActivity.java`
  - `com/kiyo/mobile/ui/login/activity/SelectCountryActivity.java`
  - `com/kiyo/mobile/ui/login/activity/VerificationLoginAuthActivity.java`
  - `com/kiyo/mobile/ui/me/bills/activity/BillsActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/AboutActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/FeedbackActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/LanguageActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/ResetBindPhoneActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/ResetPwdActivity.java`
  - `com/kiyo/mobile/ui/me/setting/activity/SettingActivity.java`
  - `com/kiyo/mobile/ui/me/shopping/activity/DressUpMallActivity.java`
  - `com/kiyo/mobile/ui/me/shopping/activity/DressUpMallBackpackActivity.java`
  - `com/kiyo/mobile/ui/me/shopping/activity/GiveAwayGoodsActivity.java`
  - `com/kiyo/mobile/ui/me/user/activity/GiftWallStateEditActivity.java`
  - `com/kiyo/mobile/ui/me/user/activity/InvitationDivisionActivity.java`
  - `com/kiyo/mobile/ui/me/user/activity/InvitationPeopleActivity.java`
  - `com/kiyo/mobile/ui/me/user/activity/MedalListActivity.java`
  - `com/kiyo/mobile/ui/me/user/activity/ModifyUserInfoActivity.java`
- **High-Signal R8 Logic Classes (87 included)**:
  - `h9/h.java`
  - `n3/u0.java`
  - `w2/n.java`
  - `n3/f0.java`
  - `a/f.java`
  - `n3/p0.java`
  - `v2/z.java`
  - `b3/i.java`
  - `d3/m.java`
  - `v2/h0.java`
  - `n3/i0.java`
  - `v2/f.java`
  - `y2/l.java`
  - `y0/c.java`
  - `y0/i.java`
  - `w5/a.java`
  - `va/a.java`
  - `b3/j.java`
  - `y0/o.java`
  - `d3/h.java`
- **Screen & Component XML Layouts (670 total, prioritized)**:
  - `res/layout/activity_login_main.xml`
  - `res/layout/activity_main_splash.xml`
  - `res/layout/activity_main.xml`
  - `res/layout/activity_about.xml`
  - `res/layout/activity_add_music_list_item.xml`
  - `res/layout/activity_bill.xml`
  - `res/layout/activity_binder_phone_number.xml`
  - `res/layout/activity_common_web_view.xml`
  - `res/layout/activity_complete_info.xml`
  - `res/layout/activity_custom_room_background.xml`
  - `res/layout/activity_debug_lazy_fragment.xml`
  - `res/layout/activity_debug_play_lottie.xml`
  - `res/layout/activity_debug_tool.xml`
  - `res/layout/activity_dress_up_mall_backpack.xml`
  - `res/layout/activity_dress_up_mall.xml`
  - `res/layout/activity_fans_list.xml`
  - `res/layout/activity_feedback.xml`
  - `res/layout/activity_forget_psw.xml`
  - `res/layout/activity_gift_good_list_item.xml`
  - `res/layout/activity_gift_wall_state_edit_list_item.xml`
  - `res/layout/activity_gift_wall_state_eidt.xml`
  - `res/layout/activity_give_goods.xml`
  - `res/layout/activity_invitation_division.xml`
  - `res/layout/activity_invitation_people.xml`
  - `res/layout/activity_layout_base_list.xml`
  - `res/layout/activity_layout_select_country.xml`
  - `res/layout/activity_local_music_list_item.xml`
  - `res/layout/activity_lucky_bag_record_list_item_header.xml`
  - `res/layout/activity_lucky_bag_record_list_item.xml`
  - `res/layout/activity_medal_list.xml`
  - `res/layout/activity_message_setting.xml`
  - `res/layout/activity_modify_info.xml`
  - `res/layout/activity_music_player_list.xml`
  - `res/layout/activity_my_wallet_layout_list_item.xml`
  - `res/layout/activity_pwd_login.xml`
  - `res/layout/activity_rank_contribute_list.xml`
  - `res/layout/activity_ranking_chat_list.xml`
  - `res/layout/activity_reset_pwd.xml`
  - `res/layout/activity_room_chat.xml`
  - `res/layout/activity_room_finished.xml`
- **Detected Backend / API URLs**:
  - `https://res.kiyolive.com/`
  - `https://facebook.com`
  - `https://.facebook.com`
  - `https://graph.%s`
  - `https://graph-video.%s`
  - `https://kiyo-bd32a-default-rtdb.firebaseio.com`

---

## 5. Strict Anti-Hallucination & Target Environment Rules
1. **MANDATORY PRE-FLIGHT READ**: Inspect Section 2 above + `03_RESOURCES_VALUES_AND_LAYOUTS.md` (Layouts are at the TOP!) + `04_APP_SOURCE_PART_01.java.txt` (Activities/Fragments are at the TOP!).
2. **IF WORKING IN GOOGLE AI STUDIO WEB BUILD (React/Vite/Next)**: Reproduce EVERY real Android Screen from Section 2 & `03_RESOURCES_VALUES_AND_LAYOUTS.md` faithfully as matching interactive web pages/views using the exact colors, labels, tabs, buttons, lists, and API endpoints—starting at `com.kiyo.mobile.ui.launch.activity.SplashActivity`.
3. **IF WORKING IN ANDROID STUDIO / GRADLE**: Work inside `02-decompiled/gradle-scaffold/` keeping exact Package ID `com.kiyo.mobile` and Activity names.
4. **VERIFICATION IN YOUR FIRST RESPONSE**: Before writing code, confirm: (a) Package ID `com.kiyo.mobile`, (b) Launcher Activity `com.kiyo.mobile.ui.launch.activity.SplashActivity`, (c) exact real Screens/Layouts from Section 2.

---

## 6. Ready-to-Use Prompt (Copy & Paste into Google AI Studio / AI IDE)
```text
اقرأ أولاً ملف 00_READ_THIS_FIRST_AI_GUIDE.md ثم افتح 03_RESOURCES_VALUES_AND_LAYOUTS.md (ستجد الشاشات والألوان في البداية مباشرة) و04_APP_SOURCE_PART_01.java.txt (ستجد الـ Activities في البداية) و02_ARCHITECTURE_API_AND_NAVIGATION.md.
أنت تعمل على التطبيق الفعلي (com.kiyo.mobile) انطلاقاً من شاشة البداية (com.kiyo.mobile.ui.launch.activity.SplashActivity).
ممنوع تماماً اختراع تطبيق تخيلي أو شاشات غير موجودة في جدول الشاشات في القسم 2.
إذا كانت بيئة العمل ويب (React/Vite في AI Studio)، ابنِ نفس الشاشات والأزرار والقوائم والألوان والنصوص العربية/الإنجليزية الفعلية المستخرجة من XML بنسبة تطابق تامة شاشة بشاشة.
قبل كتابة أي كود، اذكر لي اسم الحزمة، وشاشة البداية، و5 شاشات/ملفات layout حقيقية قرأتها من الملفات.
```
