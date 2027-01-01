সেটআপ (একবারই)
১. console.firebase.google.com > নতুন প্রজেক্ট (ফ্রি Spark প্ল্যান)।
২. Authentication > Sign-in method > Email/Password চালু করুন।
৩. Firestore Database > Create database (Production mode)। Rules ট্যাবে firestore.rules-এর সব লেখা পেস্ট করে Publish দিন।
৪. Project settings > Your apps > Web (</>) > config-এর মানগুলো config.js-এ বসান।
৫. github.com-এ "আপনার-username.github.io" নামে Public repository খুলে এই ফোল্ডারের সব ফাইল আপলোড করুন।
৬. কয়েক মিনিট পর https://আপনার-username.github.io খুলে rasurj89@gmail.com দিয়ে "নতুন একাউন্ট" খুলুন।
৭. Firestore > users > আপনার ডকুমেন্ট: role = admin, status = approved, name = Admin করুন। অ্যাপ রিফ্রেশ দিন।
৮. ফোনের Chrome > মেনু > Add to Home screen / Install app।

APK ফাইল চাইলে: pwabuilder.com-এ আপনার লিংক দিন > Package for Stores > Android।
ডাউনলোড করা zip-এর assetlinks.json রিপোতে .well-known/assetlinks.json নামে রাখুন, আর .nojekyll নামে একটি খালি ফাইল রাখুন
(না হলে অ্যাপের উপরে ঠিকানার বার দেখা যেতে পারে)।
