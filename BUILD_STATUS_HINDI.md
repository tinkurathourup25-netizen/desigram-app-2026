# DesiGram build status (महत्वपूर्ण)

इस ZIP में मौजूदा Flutter starter source के साथ Android Gradle project scaffold जोड़ा गया है।

## क्या शामिल है
- Flutter UI source (`lib/`), Appwrite client config/service, creator dashboard UI
- Node.js Express starter server
- Android app Gradle/Kotlin/Manifest scaffold (`android/`)
- Assets, website, docs और Firebase starter rules

## क्या अभी production-ready / verified नहीं है
- इस वातावरण में Flutter/Dart SDK और Android SDK उपलब्ध नहीं थे; इसलिए APK compile, install या device test नहीं किया गया।
- Gradle wrapper JAR शामिल नहीं है; Flutter tooling से Android wrapper files generate/refresh करनी होंगी।
- Appwrite की 14 monetization tables के वास्तविक IDs/columns/indexes/permissions इस source में उपलब्ध नहीं हैं। इसलिए उन्हें अनुमान से जोड़ना या duplicate tables बनाना सुरक्षित नहीं है।
- Server के monetization/payout endpoints अभी disabled (503) हैं। कोई असली कमाई, wallet balance या payout नहीं बनता।
- Ad network, payout provider, webhook signature verification, fraud checks, server-side ledger transactions और storage quota enforcement production में configure/test होने बाकी हैं।

## सुरक्षा
किसी Appwrite API key, payment secret या webhook secret को Flutter app में न रखें। इन्हें केवल सुरक्षित server environment variables में रखें। वास्तविक payout के लिए provider approval और लागू कानूनी/आयु पात्रता आवश्यक है।
