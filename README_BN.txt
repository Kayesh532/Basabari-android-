বাসাবাড়ি Android প্রোটোটাইপ — v0.2.0

এই সংস্করণে:
- বাংলা প্রবেশ/নিবন্ধন স্ক্রিনের ডেমো
- ভাড়াটিয়া ও বাড়ির মালিক মোড
- বাসা খোঁজা ও এলাকা দিয়ে ফিল্টার
- বাসার বিস্তারিত দেখা
- মালিক ড্যাশবোর্ড ও নতুন বিজ্ঞাপন যোগ
- ভাড়া পেমেন্ট স্ক্রিনে বিকাশ/নগদ নির্বাচন
- অ্যাডমিন প্যানেলের প্রাথমিক স্ক্রিন

গুরুত্বপূর্ণ:
এটি এখনো অফলাইন UI প্রোটোটাইপ; বাস্তব লগইন, বিজ্ঞাপন বা ভাড়ার তথ্য সার্ভারে সংরক্ষিত হয় না।
বিকাশ/নগদের লাইভ পেমেন্ট এই সংস্করণে চালু নয়। বাটনটি কেবল গেটওয়ে-সংযোগের অবস্থা দেখায়।
প্রত্যেক মালিকের নিজস্ব মার্চেন্ট অ্যাকাউন্টে টাকা পাঠাতে payment provider-এর অনুমোদিত
multi-merchant/sub-merchant বা marketplace settlement সুবিধা, merchant onboarding,
server-side API, webhook verification ও নিরাপদ secret storage দরকার।
অ্যাডমিন ভূমিকা production-এ সার্ভার-নিয়ন্ত্রিত হতে হবে; ডেমোতে এটি নিরাপদ নয়।

APK বানানোর জন্য:
1. ZIP extract করে Android Studio-তে BasaBari ফোল্ডার Open করুন।
2. Gradle Sync সম্পন্ন করুন।
3. Android SDK 35 ইনস্টল/নির্বাচন করুন।
4. Build > Build Bundle(s) / APK(s) > Build APK(s)।
5. পরীক্ষার আগে বাস্তব ডিভাইসে সব স্ক্রিন যাচাই করুন।

পরবর্তী production কাজ:
Firebase Auth/Firestore বা সমমানের backend, role-based security rules,
owner verification, image storage, listing moderation, payment gateway backend,
webhook/idempotency, receipt generation, privacy policy ও terms।
কোনো merchant PIN/OTP/API secret চ্যাটে বা APK-তে রাখবেন না।
