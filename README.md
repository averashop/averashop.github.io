# Avera Shop — হিসাব ও স্টক অডিট (অনলাইন + অফলাইন) — আলাদা Firebase প্রজেক্টে

## ১. Firebase প্রজেক্ট বানান
1. console.firebase.google.com → "Add project" → নাম দিন (যেমন avera-shop) → তৈরি করুন (Analytics বন্ধ রাখলেও চলবে)।
2. **Authentication** → Get started → Sign-in method → **Email/Password** চালু করুন।
3. **Authentication → Users → Add user** দিয়ে প্রতিটি ব্যবহারকারীর ইমেইল ও পাসওয়ার্ড বানান। প্রতিজনের **User UID** কপি করে রাখুন।
4. **Firestore Database** → Create database → Production mode → কাছের লোকেশন (যেমন asia-south1) বেছে নিন।
5. Firestore-এ কালেকশন `averashop_roles` বানান। প্রতিজনের UID-কে Document ID করে একটি ফিল্ড দিন: `role` (string) = `admin` অথবা `manager`।
6. **Rules** ট্যাবে `FIREBASE-RULES-AVERASHOP.txt`-এর নিয়মগুলো বসিয়ে Publish করুন।
7. **Project settings → Your apps → Web (</>)** → অ্যাপ রেজিস্টার করে কনফিগ কপি করুন এবং `firebase-config.js`-এ বসান।

## ২. সাইটে তুলুন
সব ফাইল GitHub Pages বা Netlify-তে আপলোড করুন। Authentication → Settings → Authorized domains-এ আপনার সাইটের ডোমেইন (যেমন yourname.github.io বা xyz.netlify.app) যোগ করুন।

## ৩. ব্যবহার
- লগইন করুন (প্রথমবার ইন্টারনেট লাগবে)। তারপর ইন্টারনেট না থাকলেও অ্যাপ চলে; ইন্টারনেট এলে নিজে সিঙ্ক হয়। ওপরে 🟢/🟠 চিহ্নে অবস্থা দেখা যায়।
- পুরোনো তথ্য আনতে: Avera Mart থেকে ব্যাকআপ (.json) ডাউনলোড করে "পণ্য ও রেট" পেইজে আনুন, অথবা এক্সেল আনুন।
- অ্যাডমিন: সব পেইজ ও এডিট/ডিলিট। ম্যানেজার: শুধু দৈনিক ক্যাশ জমা।

## সীমা
- দুজন একই সময়ে একই ডেটা বদলালে শেষ সেভটাই টিকবে; অডিট ও পণ্যের কাজ এক সময়ে একজন করুন।
- প্রতিটি ডেটা-গ্রুপ (পণ্য, কেনা, দৈনিক লগ ইত্যাদি) আলাদা ডকুমেন্ট, সীমা প্রায় ১ MB। কেনা বা লগ খুব বড় হলে পুরোনো বছর আলাদা করতে হবে।
