# Akhtaboot | أخطبوط
[الدليل العربي](README.ar.md)

Offline Arabic and English historical press frequency explorer. Open index.html in a modern browser, click the middle example button or paste text, enter a source citation and comma-separated phrases, then choose «تحليل النص». Export UTF-8 CSV for Excel. The interface is in Arabic.

Counts use lowercase Unicode letter/digit sequences, stripping Arabic vowel marks and tatweel and converting Arabic-Indic digits. Numbers alone are excluded from word totals. Exact token phrases may overlap and cross punctuation. No stemming or clitic splitting. Numbers from 1000 to 2099 are possible years without calendar inference. Names must be provided as search terms. No PDF import or OCR in this release.

Smoke test the fictional demo. Expect two occurrences of المدينة المنورة, one of Red Sea and two of 1938. Edit the text and verify stale results disappear. Reloading clears the working session. Please use synthetic examples when reporting bugs.

MIT license.
