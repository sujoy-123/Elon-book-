# Book Engine

## चलाने का तरीका
1. GitHub पर नया repo बनाएँ और `index.html`, `README.md` अपलोड करें।
2. Settings → Pages → Deploy from a branch → `main` / root चुनें।
3. मिले हुए link को फ़ोन के Chrome में खोलें।
4. API settings में Gemini key (aistudio.google.com) और वहीं दिख रहा कोई मौजूदा model ID भरें। Claude key (console.anthropic.com) वैकल्पिक है।
5. Title लिखें → Generate → Preview → Download (print खुलेगा, "Save as PDF" चुनें, headers/footers बंद रखें)।

## ध्यान दें
- Key सिर्फ़ आपके फ़ोन के browser में सेव होती है। Key को कभी repo में न लिखें।
- इसे दूसरे लोगों को देना हो, तो key को backend server पर रखें।
- Model को train करने की ज़रूरत नहीं है। लिखने के नियम `index.html` के prompts में हैं, वहीं बदलें।
- DeepSeek और Perplexity अभी नहीं जुड़े हैं।
