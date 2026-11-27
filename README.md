# Inspraxis | IoT Monitoring (Flutter)

Live dashboard for your ESP32 (HC-SR04, IR sensor, MAX30100) reading from Supabase `public.sensor_readings`.
Monitoring only. It cannot control the ESP32.

---
## 1. Install the tools (one time)

### Windows
1. **Android Studio**: https://developer.android.com/studio . Install it, open it, and finish the setup wizard (it installs the Android SDK).
   Then: *More Actions > SDK Manager > SDK Tools* and tick **Android SDK Command-line Tools**, then Apply.
2. **Flutter SDK**: https://docs.flutter.dev/get-started/install/windows . Download the zip, extract to `C:\src\flutter`
   (not inside Program Files), then add `C:\src\flutter\bin` to your PATH (Start menu > "Edit environment variables for your account" > Path > New).
3. Open a **new** terminal (PowerShell) and run:
   ```
   flutter doctor --android-licenses     (press y to every question)
   flutter doctor
   ```
   Fix anything marked with a red X for *Flutter* and *Android toolchain*. (Chrome / Visual Studio warnings can be ignored.)
4. In Android Studio install the Flutter and Dart plugins (Settings > Plugins) if you want to use its editor. VS Code also works.

### macOS / Linux: same idea, follow the links on docs.flutter.dev/get-started/install

---
## 2. Set up the project

Unzip this folder, open a terminal inside it (`inspraxis_iot`), then run:

```
flutter create --org com.inspraxis --project-name inspraxis_iot --platforms android .
flutter pub get
```
(`flutter create .` adds the Android folder. It will not overwrite `lib/` or `pubspec.yaml`.)

### IMPORTANT: allow internet in release builds
Open `android/app/src/main/AndroidManifest.xml` and add this line **above** `<application ...>`:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```
Without it the app works in debug but shows "No internet connection" in the APK.

Optional: change the name shown under the app icon via `android:label="..."` in the same file.

---
## 3. Add your Supabase key

Dashboard > Project Settings > **API Keys** > copy the **publishable** key (`sb_publishable_...`)
or the legacy **anon** key. **Never use the `service_role` / secret key.**

Easiest: open `lib/config/supabase_config.dart` and replace `PASTE_YOUR_PUBLISHABLE_KEY_HERE`.
Or leave the file alone and pass it at run time: `--dart-define=SUPABASE_KEY=sb_publishable_xxx`

### Allow the app to read the table (Row Level Security stays ON)
Run in Supabase *SQL Editor*:
```sql
alter table public.sensor_readings enable row level security;

create policy "app can read sensor readings"
on public.sensor_readings
for select
to anon, authenticated
using (true);
```
If you already have a SELECT policy for `anon`, skip the second statement.
Your ESP32 insert policy is separate and is not affected.
A 403 error in the app means no SELECT policy matches.

---
## 4. Run it
Plug in an Android phone (enable *Developer options > USB debugging*) or start an emulator in Android Studio (*Device Manager*).
```
flutter devices
flutter run
```
In the app: **Settings > Test connection** tells you immediately whether the key, URL and policy work.

## 5. Build the APK
```
flutter build apk --release
```
The file is `build\app\outputs\flutter-apk\app-release.apk`. Copy it to your phone and install it
(allow "install unknown apps" when asked). If you used `--dart-define` for the key, add it to the build command too.

---
## Security notes
- Any key inside an app can be extracted from the APK. Use only the publishable/anon key, with RLS limiting what it can do.
- Heart rate / SpO2 are health-related values. Keep this database to demo data; don't expose real personal health data this way.

## How it behaves
- Polls the newest reading every 15 s (1 row). It downloads the last 100 only when a new row appears. The ESP32 uploads every 60 s.
- Online / Inactive is **inferred**: online if the newest reading is under 2 minutes old.
- If a refresh fails, the last good reading stays on screen with a warning banner.
- History uses Range-header pagination (charts: up to 5,000 rows per query; table: 20 rows per page).
- Null values are skipped in statistics, never treated as 0. Settings has a switch to treat HR/SpO2 = 0 (no finger) as "no reading".
- CSV export opens the phone's share sheet.

## Structure
`lib/config` (branding, Supabase) · `models` · `services/supabase_service.dart` (all HTTP) · `repositories` ·
`providers` (state) · `screens` · `widgets` · `theme` · `utils`. Change the name/branding in `config/app_config.dart`.

---
## Run online (nothing to install): GitHub Pages
1. Create a free GitHub account, then **New repository** (name e.g. `inspraxis-iot`, set it **Public**).
2. Upload the *contents* of this folder (drag and drop in the browser, including the hidden `.github` folder; if the upload skips it, use *Add file > Create new file*, type `.github/workflows/deploy.yml` and paste the file's contents).
3. Repo **Settings > Secrets and variables > Actions > New repository secret**: name `SUPABASE_KEY`, value = your publishable key.
4. Repo **Settings > Pages > Source: GitHub Actions**.
5. Open the **Actions** tab and wait for "Deploy web app" to finish (about 3-5 minutes).
Your app is at `https://YOUR-USERNAME.github.io/inspraxis-iot/`. Every upload rebuilds it.
Note: the key ends up inside the public website code. That is fine for a publishable key with a read-only RLS policy, but never use a secret/service_role key.
