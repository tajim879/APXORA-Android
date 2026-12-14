# APXORA Android App

এটি APXORA ওয়েবসাইটের জন্য একটি Android WebView app project।

## কীভাবে ফ্রি APK build করবে (GitHub Actions)

1. ZIP extract করো।
2. GitHub-এ নতুন repository তৈরি করো, নাম `APXORA-Android`।
3. এই project-এর সব ফাইল repository-তে upload/push করো।
4. GitHub repository → **Actions** → **Build APXORA APK** → **Run workflow**।
5. Build শেষ হলে workflow run-এর নিচে **Artifacts** থেকে `APXORA-debug-apk` download করো।
6. ZIP extract করে `app-debug.apk` Android ফোনে install করো।

Push করার পরেও workflow নিজে থেকে run হবে।

## Live update
App প্রতিবার চালু হলে `https://apxora.cyou/` লোড করে। তাই ওয়েবসাইটে publish করা পরিবর্তন app-এও দেখা যাবে; website update-এর জন্য নতুন APK build দরকার নেই।

## গুরুত্বপূর্ণ
- এটি debug APK; ব্যক্তিগত পরীক্ষা/সাইডলোডের জন্য।
- Play Store প্রকাশের জন্য আলাদা signed release build ও Play Console প্রয়োজন।
- ওয়েবসাইটের login, forms ও navigation WebView-তে সাইটের নিজস্ব implementation অনুযায়ী কাজ করবে।
- External HTTPS links ফোনের browser-এ খোলে।
- App-এর package ID: `com.apxora.app`
