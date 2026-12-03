# DesiGram — Project Starter (Hindi Guide)

Aapka diya hua **original DesiGram logo** `assets/desigram_logo.jpg` mein add hai. Home screen ko aapke Instagram reference ke layout ke hisaab se banaya gaya hai: upar logo/title, gol Stories, neeche feed/reel preview aur bottom navigation.

## Is ZIP mein kya hai
- `lib/appwrite_config.dart` — aapke Appwrite Project/Database/Table/Bucket IDs.
- `lib/appwrite_service.dart` — Appwrite TablesDB se posts load/create aur Storage mein media upload karne ki service.
- `image_picker` — Gallery se photo/video select karke Appwrite Storage par upload karta hai.
- `lib/main.dart` — Flutter app ka UI aur Appwrite feed connection: Home, Stories, Search, Create, Reels, Profile.
- `assets/desigram_logo.jpg` — aapka bheja hua logo.
- `server/` — Node.js/Express API starter, health endpoint, report aur block placeholders.
- `firebase/` — Firestore aur Storage ke restrictive starter security rules.
- `website/` — responsive landing page starter.
- `docs/` — launch checklist aur feature status.

## Zaroori sach
Yeh **project source starter** hai, production-ready social network ya compiled APK nahi. App ka UI run ho sakta hai, lekin real accounts, OTP, chat, upload, video playback, likes/comments sync, AI generation, ads, payments, moderation aur creator payouts ko provider accounts, backend implementation, testing aur legal review se jodna hoga. ZIP mein koi secret API key ya bank credential nahi hai.

**₹100 referral reward, ₹50–₹500 earnings ya zero-cost payout guaranteed nahi hain.** Koi bhi paisa tabhi diya ja sakta hai jab business ke paas funded reward budget, fraud checks, verified payment provider aur applicable compliance ho. Is starter mein fake bank transfer nahi hota.

Filename mein `movie` ya `copyright` likha hona copyright ka proof nahi hai. Asli copyright moderation ke liye rights-holder reports, review workflow aur licensed content-matching provider chahiye.

## Flutter app chalane ke steps
1. Computer par Flutter SDK aur Android Studio install karein.
2. ZIP extract karein, terminal mein project folder kholein.
3. `flutter pub get`
4. `flutter run`
5. Android build ke liye `flutter build apk --release`

Agar Android Studio/Flutter setup pehle se nahi hai, pehle official Flutter installation guide follow karein: https://docs.flutter.dev/get-started/install

## Firebase jodne ke steps
1. Firebase Console mein naya project banayein.
2. Android app register karein. Android package/application ID: `in.desigram.app` (Android platform registration mein bhi yahi rakhein).
3. Firebase ki official Flutter setup instructions se FlutterFire configure karein.
4. Authentication mein phone/email providers enable karein; OTP/SMS provider ki country, quota aur billing settings check karein.
5. Firestore aur Storage create karein.
6. `firebase/firestore.rules` aur `firebase/storage.rules` ko review karke deploy karein.
7. `lib/main.dart` mein Firebase initialization/auth/repository integration developer se karwayein.

Firebase setup guide: https://firebase.google.com/docs/flutter/setup

## API server chalane ke steps
1. Node.js LTS install karein.
2. `cd server`
3. `npm install`
4. `.env.example` ko `.env` copy karke required values set karein.
5. `npm start`
6. `http://localhost:3000/health` par health response check karein.

Abhi API ke report/block routes demo placeholders hain. Public launch se pehle real authentication verification, database, authorization, validation, logging, backups, abuse controls aur HTTPS add karein.

## Feature status
| Feature | Is project mein status |
|---|---|
| Logo + Stories + Home UI | Included |
| Search/Create/Reels/Profile UI | Included starter UI |
| Real login/OTP/Google sign-in | Integration required |
| Video/photo upload + playback | Integration required |
| Chat, comments, follows, groups/pages | Integration required |
| Desi AI image/video/song/code generation | AI provider + safety layer required |
| Copyright auto-detection | Licensed matching/moderation integration required |
| Ads and revenue | Ad network approval + implementation required |
| Referral and bank payouts | Verified payment provider + funded budget + compliance required |
| Production security | Security review and testing required |
| Website hosting and download link | Hosting + signed release required |

## Play Store release checklist
- App name, package ID, icon, screenshots and privacy policy final karein.
- Data Safety form, content rating, account deletion and moderation/reporting flows complete karein.
- Release signing key securely backup karein.
- Real devices par login, upload, playback, abuse/report and network-failure tests karein.
- Google Play Console ke current policies aur fees check karein before submission.

## Important security notes
- API keys/secrets ko Flutter app mein hard-code na karein.
- Payment credentials sirf server-side secret manager/environment mein rakhein.
- Client se aaye follower/view counts ko earning eligibility ka trusted source na maanein.
- Server-side authorization, rate limits, spam/fraud checks, moderation queue aur audit logs zaroori hain.


## Appwrite connection (aapke diye hue IDs)
- Project ID: `6b0d56180010c4b7ac87`
- Database ID: `6b0d61420016465acf07`
- Posts Table ID: `6b0d69ba0009da3c6b19`
- Storage Bucket ID: `6b0d6d6600350633e845`
- Existing post columns expected: `user_id`, `username`, `caption`, `media_url`, `likes`.

**Appwrite Endpoint configured:** Aapne `https://fra.cloud.appwrite.io/v1` diya hai. Yeh Frankfurt region ka Appwrite Cloud API endpoint hai. Is project mein `lib/appwrite_config.dart` ke andar aapka endpoint aur Project ID set hain. Appwrite Console mein Android platform ko app ke package name ke saath register karna, database/table/bucket permissions dena, aur apne account se login karke upload/read test karna abhi bhi zaroori hai.

Create tab se gallery photo/video select karke Appwrite Storage bucket mein upload aur Posts table mein row create karne ka flow joda gaya hai. Iske liye Appwrite bucket par authenticated users ko create permission aur Posts table par row create/read permissions deni hongi. Appwrite Console mein Android platform bhi add hona chahiye aur package ID ko app ke Android `applicationId` se match karna hoga. Current SDK dependency `appwrite: ^28.6.1` hai aur Dart 3.10 / Flutter 3.38.1 ya newer maangti hai. Appwrite SDK docs: https://pub.dev/packages/appwrite


## Is updated ZIP mein kiye gaye sudhaar
- Appwrite Database ID ko aapke diye hue sahi ID `6b0d61420016465acf07` se update kiya.
- Posts ke existing columns `user_id`, `username`, `caption`, `media_url`, `likes` ko bilkul waise hi rakha.
- Feed mein Appwrite ke `media_url` se photo preview aur `likes` se initial like count dikhane ka support joda.
- Aapke original WebP logo ko valid JPEG asset mein convert kiya, taaki `.jpg` asset path sahi ho.
- Android package ID ko `in.desigram.app` ke roop mein document kiya.

**Build status:** Is environment mein Flutter/Dart SDK available nahi tha, isliye APK compile/run test nahi kiya gaya. Yeh source ZIP hai, ready-installed APK nahi. Login/OTP, persistent likes, comments, chat, follow system, video playback/transcoding, AI, ads aur payouts abhi production-ready nahi hain.


## कमाई / Creator Dashboard की स्थिति
ऐप में शुरुआती Creator Dashboard UI जोड़ा गया है। इसमें प्रस्तावित पात्रता लक्ष्य, 2 GB स्टोरेज allowance का विवरण, और Ads / Rewards / Payout integration की स्थिति दिखाई जाती है। यह अभी वास्तविक कमाई नहीं करता। 2 GB सीमा लागू करने, विज्ञापन दिखाने, सही views गिनने और भुगतान करने के लिए सुरक्षित server-side implementation तथा provider approval जरूरी है। किसी भी कमाई की गारंटी नहीं है।


## कमाई सिस्टम — विस्तारित मॉड्यूल सूची
इस अपडेट में Creator Dashboard को Ads, Creator Eligibility, Creator Rewards, Referral, Wallet/Payouts, 2 GB Storage, Server Cost और Admin Safety की अलग-अलग स्थिति दिखाने के लिए विस्तारित किया गया है। Server API में monetization status तथा disabled integration endpoints जोड़े गए हैं; वे नकली कमाई नहीं बनाते। पूरा विवरण `docs/MONETIZATION_IMPLEMENTATION_HINDI.md` में है।

**ध्यान दें:** ये UI और integration scaffolding हैं, पूर्ण live earning system नहीं। असली विज्ञापन, सत्यापित views, ledger, referral funding, storage quota enforcement और payouts के लिए database/authentication, provider approvals, server implementation, compliance और testing अभी जरूरी हैं।
