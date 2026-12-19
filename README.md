# Viral Videos Site (Firebase Cloud Database + GitHub Pages)

`500+` ইমেজ বা ভিডিওর জন্য বারবার `config.json` আপলোড করার দরকার নেই। এই প্রজেক্টটি **Firebase Firestore** ব্যবহার করে—তাই `admin.html` থেকে একবার সেভ করলেই সব ইউজারের `index.html`-এ সাথে সাথে আপডেট দেখাবে।

## ফাইলগুলো
- `index.html` — ইউজার পেজ (অ্যাডমিন লোগো লুকানো, রোটেটিং অ্যাড 10s ON / 5s OFF লেবেল ছাড়া, Pagination/Load More, কপিরাইট ফুটার)।
- `admin.html` — অ্যাডমিন প্যানেল (সরাসরি Cloud Database-এ সেভ, ক্যাটাগরি ড্রপডাউন অ্যারো, অটো কোলন `MM:SS`, সার্চ, এবং Bulk JSON Import/Export)।
- `firebase-config.js` — আপনার Firebase প্রজেক্টের কী এখানে বসাবেন।

## ৫ মিনিটে সেটআপ গাইড
1. **Firebase Console** (https://console.firebase.google.com/) এ গিয়ে একটি ফ্রি প্রজেক্ট তৈরি করুন।
2. বাম মেনু থেকে **Firestore Database → Create database** এ ক্লিক করে টেস্ট মোডে (`Start in test mode`) তৈরি করুন।
3. **Project Settings → General → Your apps** থেকে একটি **Web app (`</>`)** অ্যাড করুন।
4. সেখানে পাওয়া `firebaseConfig` অবজেক্টটি কপি করে এই ফোল্ডারের `firebase-config.js` ফাইলে পেস্ট করুন।
5. সব ফাইল (`index.html`, `admin.html`, `firebase-config.js`, `README.md`) GitHub রিপোজিটরিতে আপলোড করুন এবং **Settings → Pages** চালু করুন।

## আগের config.json এক ক্লিকে ইমপোর্ট
একবার `admin.html` খুলে উপরের **Bulk Import JSON** বাটনে ক্লিক করে আপনার পুরোনো `config.json` আপলোড করে দিন—`500+` ভিডিও একসাথেই Cloud Database-এ চলে যাবে!
