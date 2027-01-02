# Favorite CMS Universal 2.0.0: ব্যবহার নির্দেশিকা

Favorite CMS দিয়ে ব্লগ, ওয়েবসাইট, অনলাইন সেবা আর বিক্রির সাইট চালানো যায়। একই সাইট দুই engine-এর যেকোনোটায় চলে: **Core PHP** বা **Laravel**। মেনুর নাম স্ক্রিনে যেমন দেখবেন, তেমনই ইংরেজিতে লেখা হলো।

## ১. কী লাগবে

- HTTPS চালু হোস্টিং, MySQL বা MariaDB ডাটাবেস।
- PHP 8.1 বা নতুন (Laravel-এর জন্য **8.3 বা নতুন**), সাথে PDO MySQL, mbstring, sodium, curl, ZipArchive।
- হোস্টিং থেকে `favoriteweb.net`-এ বাইরের দিকে HTTPS সংযোগ খোলা থাকতে হবে।
- Node.js, Composer বা আলাদা কোনো সার্ভিস লাগে না।

## ২. নতুন সাইট বসানো

1. হোস্টিং-এ একটা খালি ডাটাবেস আর ডাটাবেস ইউজার বানান।
2. GitHub Releases থেকে `Favorite-CMS-Universal-v2.0.0.zip` নামান ("Source code" ফাইল নয়), সাইটের root ফোল্ডারে তুলে extract করুন।
3. ডোমেইন খুললে installer আসবে। ডাটাবেসের তথ্য দিন, **Core PHP** না **Laravel** বেছে নিন, অ্যাডমিন অ্যাকাউন্ট বানান।
4. সাইট নিজে থেকেই Favorite Server-এ যুক্ত হয়ে **Free License** পায়। কোনো key বা code দিতে হয় না।

## ৩. আপডেট

আগে ফাইল আর ডাটাবেসের ব্যাকআপ নিন। তারপর **Admin → Updates** → পুরো ZIP আপলোড → validate → install। কনটেন্ট, ইউজার, আপলোড, plugin, theme আর সেটিংস থেকে যায়। চলতি সাইটের উপর ZIP extract করবেন না।

## ৪. Engine বদলানো

**Admin → Tools → CMS Edition** (super administrator আর পাসওয়ার্ড লাগবে)। বদলের আগে কার্ডেই লেখা থাকে কী চলবে আর কী বন্ধ হবে।

- ডাটাবেস, সেটিংস, ইউজার আর ফাইল একই থাকে, কিছু সরাতে হয় না।
- দুই engine-এর জন্য বানানো plugin ও theme চলতে থাকে। বাকি plugin বন্ধ থাকে, মুছে যায় না; theme না চললে default theme দেখায়।
- যেকোনো সময় আগের engine-এ ফেরা যায়।

## ৫. ফিচার

**কনটেন্ট:** Posts, Pages, Media, Comments, ক্যাটাগরি ও ট্যাগ, নিজের মতো নতুন কনটেন্ট টাইপ (**Tools → Content Types**), শিডিউল করে প্রকাশ।

**চেহারা:** Themes, Customizer, Menus, টেনে সাজানো Widgets, লোগো ও favicon, light/dark mode।

**ইউজার ও নিরাপত্তা:** Roles ও permissions, দুই ধাপের যাচাই (Authenticator অ্যাপ, recovery code), সাইন-ইন করা ডিভাইস দেখা ও বের করে দেওয়া, সাইন-ইন ইতিহাস, নতুন ডিভাইসে ই-মেইল সতর্কতা।

**Protection (Settings → Protection):** bot ও spam ঠেকানো, CAPTCHA, নিরাপত্তা header, IP ব্লক, জরুরি মোড (readonly, shield, lockdown, safe), কনটেন্ট কপি নিরুৎসাহিত করা।

**SEO (Admin → SEO):** sitemap, robots.txt, meta ট্যাগ, structured data, IndexNow, SEO অডিট।

**ই-মেইল (Settings → SMTP):** Google দিয়ে, SMTP বা PHP Mail; ই-মেইলের লেখা নিজের মতো বদলানো যায় (**Email Templates**)।

**রক্ষণাবেক্ষণ:** এক cron-এ সব scheduled task (cron না থাকলেও হালকা কাজ চলে), ডাটাবেস ও পুরো সাইটের ব্যাকআপ, restore, স্বাক্ষরিত আপডেট, ফাইল নষ্ট হলে safe repair, maintenance mode।

## ৬. Plugin

Plugin আলাদা ZIP। **Admin → Plugins → Upload** দিয়ে বসান, তারপর Activate। পুরোনোর উপর নতুন ZIP তুললে ডাটা থাকে।

| Plugin | কাজ | Core PHP | Laravel |
|---|---|:---:|:---:|
| **Favorite Pay** | পেমেন্ট: ম্যানুয়াল (bKash, Nagad ইত্যাদি, অ্যাডমিন Confirm/Cancel করেন) আর অটো gateway, wallet, withdraw, পুরো ইতিহাস | ✓ | ✓ |
| **Favorite Digital** | ডাউনলোডের পণ্য ও মেম্বারশিপ বিক্রি, সুরক্ষিত ডাউনলোড, অর্ডার, refund (Favorite Pay লাগে) | ✓ | ✓ |
| **Favorite Web Tools** | অনলাইন tool-এর সাইট: formatter, converter, QR ইত্যাদি; tool ও design ZIP import, embed, API | ✓ | ✓ |

**লাইসেন্স:** CMS বিনামূল্যে। Paid plugin প্রথমবার ব্যবহারে **৭ দিনের free trial** দেয়, তারপর লাইসেন্স কিনতে হয়। **Plugins** পাতায় অবস্থা আর **Buy** বোতাম থাকে। দাম ও মেয়াদ প্রকাশক ঠিক করেন।

**নিয়ম:** লাইসেন্স এড়ানোর জন্য CMS বা plugin-এর কোড বদলে চালালে সেই সাইট ban করা হতে পারে।

### Favorite Pay চালানো (সবার আগে বসান)

1. **Favorite Pay → Manual Methods:** bKash, Nagad, Rocket বা ব্যাংকের নম্বর দিন। ক্রেতার কাছে কী কী তথ্য চাইবেন (মোবাইল নম্বর, TrxID) ঠিক করুন।
2. অটো পেমেন্ট চাইলে **Favorite Pay → Automatic Gateways** (bKash, EPS, Binance): অ্যাকাউন্টের তথ্য দিয়ে সংযোগ পরীক্ষা করুন। bKash ও EPS শুধু টাকায় (BDT) চার্জ করে। অটো পেমেন্ট নিজে থেকেই নিশ্চিত হয়।
3. ম্যানুয়াল পেমেন্ট এলে **Favorite Pay → Payment Approvals:** আগে নিজের bKash, Nagad বা ব্যাংকের হিসাবে টাকা এসেছে কিনা দেখুন, তারপর **Confirm** বা **Cancel** করুন।
4. ক্রেতা নিজের wallet আর পেমেন্টের ইতিহাস দেখেন `/account/wallet` ও `/account/payments` পাতায়।

### Favorite Digital চালানো (Favorite Pay লাগে)

1. **Digital Store → Digital Products:** পণ্যের নাম, দাম, ফাইল আর ছবি দিন। **Services**, **Packages** ও **Memberships** একই মেনুতে।
2. **Digital Store → Settings:** একজন ক্রেতা কতবার ডাউনলোড করতে পারবেন (শুরুতে ৩ বার)।
3. **Digital Store → Orders:** সব অর্ডার, তার অবস্থা আর refund।
4. দোকানের পাতা `/store`। ক্রেতা নিজের কেনা জিনিস দেখেন `/account/orders` ও `/account/downloads` পাতায়।

### Favorite Web Tools চালানো

1. শুরুতে কোনো tool থাকে না। **Web Tools → Categories**-এ ক্যাটাগরি বানান।
2. **Web Tools → All Tools:** **Add New Tool** দিয়ে বানান, অথবা **Import Tool JSON** দিয়ে JSON বা ZIP আনুন (আগে Draft হিসেবে আসে)।
3. Publish করা tool `/tools` পাতায় দেখা যায়। প্রতিটা tool সবার জন্য, শুধু লগইন করা ইউজার বা শুধু সদস্যদের জন্য রাখা যায়।

## ৭. সুবিধা

- এক সাইটে দুই engine, ডাটা না সরিয়ে বদলানো যায়।
- সাধারণ shared hosting-এই চলে, টার্মিনাল লাগে না।
- নিরাপত্তা, SEO, ব্যাকআপ আর আপডেট CMS-এর ভেতরেই।
- বানানো কনটেন্ট, plugin-এর ডাটা আর সেটিংস দুই engine-এ একই থাকে।

## ৮. অসুবিধা ও সীমাবদ্ধতা

- **Favorite Server-এর সংযোগ লাগে।** কিছু গুরুত্বপূর্ণ কোড ZIP-এ থাকে না, Server থেকে আসে। সংযোগ না পেলে সাইট **৩ দিন** চলে, তারপর ভিজিটররা "Favorite Server connection required" পাতা দেখেন (সংযোগ ফিরলেই সাইট ফেরে)।
- ডোমেইন যাচাই না হওয়া সাইট (local বা অস্থায়ী ঠিকানা) ৩ দিন পর্যন্ত চলে।
- প্ল্যাটফর্মের মালিক কোনো সাইটকে warning, suspend বা ban করতে পারেন।
- Laravel-এ এখনো চলে না: **Favorite Shop, Page Builder, Multimedia, App Store, Courier & Fraud Checker** আর **Favorite Web theme**। এগুলো লাগলে Core PHP-তে থাকুন।
- plugin দিয়ে theme-এর পুরো পাতা বদলে দেওয়ার কিছু বিশেষ ব্যবস্থা Laravel-এ কাজ করে না।
- অটো পেমেন্ট gateway চালু করার পর নিজের অ্যাকাউন্টে ছোট অঙ্কে একবার পরীক্ষা করে নিন।
- নতুন সংস্করণ বসানোর আগে সবসময় ব্যাকআপ নিন।

## ৯. সমস্যা হলে

- **Laravel-এ পাতা খোলে না:** File Manager-এ `storage/engine.json`-এর নাম বদলে `engine.json.off` করুন। সাইট Core PHP-তে চলবে, ডাটা একই থাকবে।
- **"Favorite Server connection required":** `/admin/login`-এ ঢুকুন, **Connection recovery** পাতায় **Check automatic connection** চাপুন। হোস্টিং-এ curl ও sodium চালু আছে কিনা, সার্ভারের ঘড়ি ঠিক কিনা, বাইরের HTTPS খোলা কিনা দেখুন।
- **জরুরি মোডে আটকে গেলে:** `storage/emergency.lock` ফাইল মুছুন।
- **ফাইল নষ্ট হলে:** `/admin/login?safe_repair=1` দিয়ে ঢুকে অফিসিয়াল ZIP দিয়ে মেরামত করুন।
- **Authenticator হারালে:** সাইন-ইনে recovery code দিন।

## ১০. নিরাপত্তা

আপনার পাসওয়ার্ড আর recovery code কাউকে দেবেন না। CMS বা plugin ব্যবহার করতে কোনো key ফাইল লাগে না।
