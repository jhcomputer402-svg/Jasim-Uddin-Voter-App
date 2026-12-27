# অনলাইনে APK তৈরি করার সহজ নিয়ম (Android Studio ছাড়াই)

এই প্রজেক্টে GitHub Actions workflow যোগ করা আছে। GitHub-এর বিনামূল্যের Actions runner-এ Android APK build হবে।

## ধাপ
1. https://github.com এ একটি অ্যাকাউন্ট খুলুন বা লগইন করুন।
2. **New repository** তৈরি করুন; নাম দিন `Jasim-Uddin-Voter-App`।
3. এই ZIP ফাইল Extract করুন।
4. Extract করা ফোল্ডারের ভেতরের সব ফাইল ও `.github` ফোল্ডারসহ GitHub repository-তে Upload করুন। `.github/workflows/android-apk.yml` ফাইলটি অবশ্যই থাকতে হবে।
5. GitHub repository-তে **Actions** ট্যাব খুলুন।
6. **Build Android APK** workflow নির্বাচন করে **Run workflow** চাপুন (অথবা `main` branch-এ ফাইল upload হলে build স্বয়ংক্রিয়ভাবে শুরু হবে)।
7. Build সফল হলে workflow run-এর নিচে **Artifacts** অংশে `Jasim-Uddin-Voter-App-APK` ডাউনলোড করুন।
8. ZIP extract করলে `app-debug.apk` পাবেন। Android ফোনে ফাইলটি খুলে ইনস্টল করুন।

## গুরুত্বপূর্ণ
- এটি debug APK; Play Store-এ প্রকাশের জন্য signed release build আলাদা করে করতে হবে।
- GitHub-এ আপলোড করা source code public repository করলে সবার কাছে দৃশ্যমান হবে। ব্যক্তিগত রাখতে repository-টি **Private** করুন।
- এই অ্যাপের PDF অনুসন্ধান বর্তমানে text-based PDF-এর জন্য; স্ক্যান করা PDF-এ OCR নেই।
- ভোটার তালিকার ব্যক্তিগত তথ্য অনুমোদিত ও আইনসম্মত উদ্দেশ্যে ব্যবহার করুন।
