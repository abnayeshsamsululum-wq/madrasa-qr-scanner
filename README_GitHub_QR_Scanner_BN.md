# মাদরাসা QR Scanner — GitHub Pages

এই রিপোজিটরিতে শুধু `scanner.html` থাকবে। মূল মাদরাসা অ্যাপ, লগইন, অনুমতি, শিক্ষার্থীর তথ্য, হাজিরা যাচাই ও Google Sheets ডেটাবেজ Google Apps Script-এই থাকবে। GitHub পেজ কেবল ক্যামেরা দিয়ে QR পড়ে মূল অ্যাপে পাঠাবে।

## GitHub-এ প্রথমবার সেটআপ

1. https://github.com এ গিয়ে একটি অ্যাকাউন্ট তৈরি করুন বা লগইন করুন।
2. ডান পাশের **+ → New repository** নির্বাচন করুন।
3. Repository name দিন `madrasa-qr-scanner`। **Public** নির্বাচন করে **Create repository** চাপুন।
4. **Add file → Create new file** নির্বাচন করুন। ফাইলের নাম দিন `scanner.html`।
5. এই প্যাকেজের `scanner.html` ফাইলের সম্পূর্ণ কোড কপি করে GitHub-এ পেস্ট করুন। নিচে **Commit changes** চাপুন।
6. আবার **Add file → Create new file** দিয়ে `index.html` নামে আরেকটি ফাইল তৈরি করুন। প্যাকেজের `index.html`-এর কোড পেস্ট করে **Commit changes** চাপুন।
7. Repository-তে **Settings → Pages** খুলুন। **Build and deployment** অংশে **Deploy from a branch** নির্বাচন করুন।
8. Branch হিসেবে `main` এবং folder হিসেবে `/(root)` নির্বাচন করে **Save** চাপুন।
9. এক বা কয়েক মিনিট পর Pages URL তৈরি হবে। সেটি সাধারণত হবে:
   `https://YOUR-GITHUB-USERNAME.github.io/madrasa-qr-scanner/scanner.html`

## Google Apps Script-এ সংযোগ

1. আপনার Apps Script প্রজেক্ট খুলুন। বর্তমান `Index.html` ফাইলের ব্যাকআপ রাখুন।
2. এই প্যাকেজের বাইরে দেওয়া আপডেট করা `Index.html` ফাইলের কোড Apps Script-এর `Index.html`-এ বসান। **Code.gs পরিবর্তন করার প্রয়োজন নেই**, যদি আপনার বর্তমান `Code.gs`-এ `markStudentAttendance` এবং `listAttendance` ফাংশন থাকে।
3. `Index.html`-এর JavaScript অংশে এই লাইনটি খুঁজুন:
   `const QR_SCANNER_URL='https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/scanner.html';`
4. `YOUR-GITHUB-USERNAME` এবং `YOUR-REPOSITORY`-এর জায়গায় আপনার আসল GitHub username ও repository name বসান। যেমন:
   `const QR_SCANNER_URL='https://rahim123.github.io/madrasa-qr-scanner/scanner.html';`
5. Apps Script-এ Save করুন। **Deploy → Manage deployments → Edit (পেন্সিল) → Version: New version → Deploy** করুন।
6. আপনার Apps Script `/exec?page=admin` লিংক নতুন করে খুলুন। QR হাজিরা বিভাগে গিয়ে **ক্যামেরা চালু করুন** চাপুন। পপ-আপ ব্লক হলে script.google.com-এর জন্য Pop-ups অনুমতি দিন।

## পরীক্ষা

- প্রথমে একটি পরীক্ষামূলক শিক্ষার্থীর আসল QR কার্ড স্ক্যান করুন।
- মূল অ্যাপে শিক্ষার্থীর নাম/আইডি ও হাজিরার ফলাফল দেখাচ্ছে কি না দেখুন।
- একই QR দ্বিতীয়বার স্ক্যান করে duplicate নিয়ম কাজ করছে কি না পরীক্ষা করুন।
- ক্যামেরা চালু না হলে GitHub Pages URL অবশ্যই `https://` দিয়ে খুলুন এবং ব্রাউজারের Camera permission Allow করুন।

## নিরাপত্তা

- GitHub-এ `Code.gs`, Spreadsheet ID, কোনো পাসওয়ার্ড, token, শিক্ষার্থীর তালিকা বা ব্যক্তিগত তথ্য আপলোড করবেন না।
- GitHub Scanner কোনো Google Sheets/API-তে সরাসরি প্রবেশ করে না। QR তথ্য `postMessage` দিয়ে মূল অ্যাপের উইন্ডোতে ফেরত দেয়; মূল Apps Script সার্ভার QR যাচাই করে হাজিরা সংরক্ষণ করে।
- `Index.html`-এ GitHub Pages origin যাচাই করা আছে; তাই অচেনা origin থেকে আসা scan message গ্রহণ করা হয় না।
