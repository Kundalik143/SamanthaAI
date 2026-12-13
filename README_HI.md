# Samantha AI Mobile Prototype v0.2

यह मोबाइल-फ्रेंडली PWA प्रोटोटाइप है। इसमें:
- Samantha-थीम वाला चैट इंटरफेस
- हिंदी वॉइस इनपुट (ब्राउज़र SpeechRecognition उपलब्ध होने पर)
- फोन/ब्राउज़र Text-to-Speech
- टाइप करके संदेश भेजना
- सीमित स्थानीय डेमो जवाब

## महत्वपूर्ण सीमाएँ
- अभी असली AI model/backend कनेक्ट नहीं है।
- यह full HER-जैसा assistant नहीं है।
- "Hey Samantha" always-on wake word अभी शामिल नहीं है।
- ब्राउज़र speech recognition और आवाज़ Android/Chrome व उपलब्ध भाषा पैक पर निर्भर हैं।
- माइक्रोफोन बटन दबाने पर ही सक्रिय होता है।
- PWA को इंस्टॉल करने के लिए HTTPS hosting चाहिए (जैसे GitHub Pages)। ZIP को सीधे खोलने से install prompt नहीं मिलेगा।

## मोबाइल पर अगला कदम
इस ZIP को extract करके `index.html`, `manifest.webmanifest` और `sw.js` को HTTPS hosting पर प्रकाशित करना होगा। फिर Android Chrome में साइट खोलकर menu → Add to Home screen / Install app चुनें।
