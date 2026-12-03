# DesiGram APK Build (Hindi)

इस प्रोजेक्ट में GitHub Actions का Android APK build workflow जोड़ा गया है।

## जरूरी बात
- यह ZIP अभी APK नहीं है; यह source project और cloud-build workflow है।
- APK तभी बनेगी जब पूरा project GitHub repository में upload/push होगा और GitHub Actions build सफल होगा।
- Build में compile error आया तो GitHub Actions के log के अनुसार code ठीक करना होगा।
- APK इस repository के Actions → workflow run → Artifacts में `desigram-release-apk` नाम से मिलेगी।
- Appwrite endpoint/project/database की public configuration source में रह सकती है, लेकिन API keys, payment secrets या admin secrets कभी source code में न डालें।
- यह build workflow किसी production feature, payment, ads, creator payout या database permission की पूर्णता की गारंटी नहीं देता।
