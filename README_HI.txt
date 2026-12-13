BHARAT PANCHANG 2027 — Android Studio प्रोजेक्ट

यह ZIP Android Studio में खुलने वाला शुरुआती Android wrapper project है।
वेब प्रोटोटाइप app/src/main/assets/ में रखा गया है और MainActivity WebView में खोलता है।

APK बनाने के लिए:
1. Android Studio (स्थिर संस्करण) और Android SDK इंस्टॉल करें।
2. इस ZIP को extract करें।
3. Android Studio > Open > BharatPanchangAndroid फोल्डर चुनें।
4. Gradle sync पूरा होने दें और जरूरत पड़ने पर Android SDK Platform 35 इंस्टॉल करें।
5. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
6. टेस्ट APK app/build/outputs/apk/debug/app-debug.apk में मिलेगा।

सीमाएँ:
- यह अभी शुरुआती UI wrapper है, पूर्ण धार्मिक पंचांग नहीं।
- त्योहार/तिथि/मुहूर्त/ग्रहण/हिजरी डेटा और वास्तविक scheduled notifications अभी जोड़े नहीं गए हैं।
- Play Store release के लिए signed AAB, privacy policy, store listing, screenshots और परीक्षण आवश्यक हैं।
- Google Play developer account और प्रकाशन की प्रक्रिया खाता-धारक/अभिभावक को पूरी करनी चाहिए; नाबालिग स्वयं developer account की पात्रता पूरी न कर पाए।
