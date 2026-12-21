# Module 18: YouTube ও Social Media-র জন্য Content তৈরি

> **কেন এটা জরুরি:** একটা ভালো video বা post-এর পেছনে সবচেয়ে বেশি সময় যায় আইডিয়া, research, script, title, description, আর একই content বিভিন্ন platform-এর জন্য নতুন করে সাজানোয়। Claude এই কাজগুলোয় আপনার সময় অর্ধেক বা তার চেয়েও কমিয়ে দিতে পারে, আর আপনি মনোযোগ দিতে পারেন ক্যামেরার সামনে আর নিজের স্বকীয়তায়।

**সময়:** ২ ঘণ্টা (setup + একটা পূর্ণ video-র workflow) · **Level:** Beginner → Power user · **লাগবে:** claude.ai account (Pro হলে ভালো), ঐচ্ছিক: Google Drive connector, Cowork

> **Claude কী করে আর কী করে না:** Claude লেখা, পরিকল্পনা, research, analysis, আর artifact (thumbnail-এর খসড়া layout, chart, ছোট tool) বানাতে পারে। এটা video record, edit বা আসল ছবি/কণ্ঠস্বর তৈরি করে না; সেজন্য আপনার camera, editing software (যেমন DaVinci Resolve, CapCut, Premiere) আর design tool (Canva, Photoshop) লাগবে। Claude সেগুলোর জন্য ঠিক কী করতে হবে তার পরিকল্পনা আর লেখা দেয়।

---

## ১. পুরো workflow এক নজরে

```
আইডিয়া → Research → Outline → Script → Hook/Title/Thumbnail ধারণা
   → Record/Edit (আপনি) → Description/Tags/Chapters → Shorts/Reels/Posts-এ রূপান্তর
   → Publish → Comment-এর উত্তর → Analytics দেখে পরের video উন্নত করা
```

প্রতিটা ধাপে Claude কোথায় কাজে লাগে, নিচে ধাপে ধাপে দেখানো হলো।

## ২. একবারের setup: "YouTube Channel" Project

একটা project বানান (Module 06), নাম দিন যেমন **My YouTube Channel**।

**Knowledge-এ রাখুন:**
- `channel-profile.md`: channel-এর বিষয়, লক্ষ্য দর্শক (বয়স, দেশ, দক্ষতার স্তর), ভাষা, video-র দৈর্ঘ্য, upload-এর সময়সূচি।
- `my-voice.md`: আপনার আগের ২–৩টা সফল video-র script বা transcript (আপনার বলার ধরন শেখাতে)।
- `top-videos.csv`: YouTube Studio থেকে export করা analytics (title, views, CTR, average view duration)।
- `brand.md`: রং, font, intro/outro-এর লাইন, যে শব্দ বা বিষয় এড়াবেন।

**Instructions:**

```text
## তুমি কে
তুমি আমার YouTube channel-এর content strategist আর scriptwriter।

## Channel
Bengali tech tutorial channel, দর্শক: বাংলাদেশ ও ভারতের নতুন programmer আর
IT শিক্ষার্থী। ভাষা: বাংলা, technical term ইংরেজিতে। Video: ৮–১২ মিনিট।

## লেখার নিয়ম
- my-voice.md-এর মতো কথ্য, বন্ধুসুলভ বাংলা। বইয়ের ভাষা নয়।
- প্রথম ১৫ সেকেন্ডে একটা শক্ত hook।
- প্রতি ৬০–৯০ সেকেন্ডে একটা "pattern break" (প্রশ্ন, উদাহরণ, screen demo)।
- তথ্য নিশ্চিত না হলে চিহ্নিত করো [যাচাই করুন]; কখনো পরিসংখ্যান বানাবে না।
- ক্লিকবেইট মিথ্যা নয়: title যা প্রতিশ্রুতি দেয়, video তা দেবে।
```

💡 একটা **skill**-ও বানাতে পারেন (Module 07), যেমন `youtube-script` বা `video-repurpose`, যাতে আপনার format যেকোনো chat-এ প্রয়োগ হয়।

## ৩. আইডিয়া আর research

**আইডিয়া বের করা:**
```text
আমার channel-profile আর top-videos.csv দেখো। কোন ধরনের video সবচেয়ে ভালো
চলেছে আর কেন, বিশ্লেষণ করো (code দিয়ে হিসাব করো)। তারপর ২০টা নতুন video
আইডিয়া দাও: প্রতিটার জন্য working title, কার জন্য, কেন এখন, আর
কঠিনতা (সহজ/মাঝারি/কঠিন)। সবচেয়ে সম্ভাবনাময় ৫টা চিহ্নিত করো।
```

**Trend আর research** (web search চালু করুন, বড় বিষয়ে Research mode):
```text
"Docker for beginners" বিষয়ে এই মাসে YouTube-এ বাংলা ও ইংরেজিতে কী ধরনের
video আছে, দর্শক comment-এ কী প্রশ্ন করছে, আর কোন অংশ কেউ ভালোভাবে
ব্যাখ্যা করেনি খোঁজো। Source সহ দাও। আমার video কীভাবে আলাদা হতে পারে
তার ৩টা angle প্রস্তাব করো।
```

⚠️ Web search-এর তথ্য, পরিসংখ্যান আর দাম সবসময় source খুলে যাচাই করুন।

## ৪. Outline আর script

**Outline আগে, script পরে** (আগে কাঠামো ঠিক হলে script ভালো হয়):

```text
Video: "Docker শিখুন ১০ মিনিটে: একদম শূন্য থেকে"
৮–১০ মিনিটের একটা outline দাও: hook, কেন শিখবেন, ৪–৫টা মূল অংশ
(প্রতিটায় কোন demo দেখাব), সাধারণ ভুল, সারাংশ, CTA। প্রতি অংশের আনুমানিক
সময় দাও।
```

তারপর:
```text
এই outline থেকে পূর্ণ script লেখো, my-voice.md-এর ধরনে। Format:
[সময়] | যা বলব | Screen-এ যা দেখাব (B-roll/demo/text overlay)
Hook-এর ৩টা বিকল্প version দাও। মোট শব্দ ~১,২০০ (প্রায় ৯ মিনিট)।
```

**Script উন্নত করার prompt:**
- *"যেখানে দর্শক বিরক্ত হয়ে চলে যেতে পারে সেই অংশগুলো চিহ্নিত করো আর ঠিক করো।"*
- *"প্রতিটা technical term প্রথমবার আসলে এক লাইনে সহজ ব্যাখ্যা যোগ করো।"*
- *"Teleprompter-এর জন্য ছোট ছোট বাক্যে ভাঙো।"*

## ৫. Hook, title আর thumbnail ধারণা

```text
এই video-র জন্য ১০টা title দাও (৬০ অক্ষরের কম): ৪টা বাংলায়, ৩টা
বাংলা-ইংরেজি মিশিয়ে, ৩টা ইংরেজিতে। প্রতিটার পাশে কোন মানসিক trigger
(কৌতূহল, ভয়, লাভ, দ্রুততা) ব্যবহার হয়েছে লেখো। তারপর ৫টা thumbnail
ধারণা: মূল দৃশ্য, মুখের অভিব্যক্তি, ৩–৪ শব্দের লেখা, রং।
```

💡 Thumbnail-এর layout দ্রুত দেখতে বলুন: *"এই thumbnail ধারণার একটা ১২৮০×৭২০ SVG mockup artifact হিসেবে বানাও।"* চূড়ান্ত thumbnail Canva/Photoshop-এ আপনার আসল ছবি দিয়ে বানান।

## ৬. Description, tags, chapters (SEO)

Video edit শেষে আপনার চূড়ান্ত script বা YouTube-এর auto transcript paste করুন:

```text
এই transcript থেকে বানাও:
1. YouTube description: প্রথম ২ লাইনে মূল keyword আর আকর্ষণ; তারপর video-তে
   কী শিখবেন (bullet); resource link-এর জায়গা; social link-এর জায়গা।
2. Chapters (timestamp সহ, 00:00 দিয়ে শুরু), transcript-এর সময় অনুযায়ী।
3. ১৫টা tag আর ৩টা hashtag (বাংলা আর ইংরেজি মিশিয়ে)।
4. একটা pinned comment যা আলোচনা শুরু করবে।
```

## ৭. একটা video থেকে অনেক content (repurposing)

```text
এই ১০ মিনিটের transcript থেকে বানাও:
- ৩টা YouTube Shorts / Instagram Reels / TikTok script (প্রতিটা ৩০–৪৫ সেকেন্ড,
  প্রথম ২ সেকেন্ডে hook, শেষে মূল video-র দিকে নির্দেশ)। কোন timestamp
  থেকে clip কাটব তাও বলো।
- ১টা Facebook post (বাংলা, ১৫০ শব্দ)।
- ১টা LinkedIn post (ইংরেজি, professional)।
- ১টা X/Twitter thread (৫–৭টা post)।
- ১টা blog article-এর খসড়া (১,০০০ শব্দ, heading সহ)।
- ১টা newsletter অংশ (১০০ শব্দ)।
```

💡 এই কাজটা একটা **skill** (`video-repurpose`) বানিয়ে ফেলুন, অথবা **Cowork**-এ দিন: *"Transcripts/ folder-এর নতুন transcript থেকে উপরের সব বানিয়ে Repurposed/<video-name>/ folder-এ আলাদা file হিসেবে রাখো।"*

## ৮. Content calendar

```text
আগামী মাসের জন্য একটা content calendar Excel file বানাও: প্রতি সপ্তাহে ২টা
long video আর ৪টা Shorts। Column: তারিখ, platform, title, ধরন, অবস্থা
(আইডিয়া/script/record/edit/publish), দায়িত্ব। আমার ২০টা আইডিয়া থেকে বাছো।
```

Cowork scheduled task দিয়ে প্রতি সোমবার: *"এই সপ্তাহের calendar দেখে যে video-র script বাকি সেগুলোর outline বানিয়ে Drafts/-এ রাখো।"*

## ৯. Comment আর community

- *"এই ৫০টা comment (paste করলাম) ভাগ করো: প্রশ্ন, প্রশংসা, অভিযোগ, spam। প্রশ্নগুলোর উত্তরের খসড়া দাও, আর পরের video-র জন্য আইডিয়া বের করো।"*
- উত্তর নিজে পড়ে, নিজের ভাষায় ঠিক করে post করুন। Comment-এ ব্যক্তিগত তথ্য থাকলে সেটা AI-তে দেওয়ার আগে ভাবুন।

## ১০. Analytics দেখে উন্নতি

YouTube Studio থেকে CSV export করে upload করুন:

```text
এই analytics বিশ্লেষণ করো (code দিয়ে): কোন video-র CTR আর average view
duration সবচেয়ে ভালো/খারাপ, কোন বিষয়/দৈর্ঘ্য/title-এর ধরন ভালো চলে,
আর retention কোথায় পড়ে যায় (যদি data থাকে)। Chart দাও আর পরের ৫টা video-র
জন্য ৫টা নির্দিষ্ট পরিবর্তন সুপারিশ করো।
```

## ১১. নিয়ম, সততা আর copyright (অবশ্যই পড়ুন)

1. **AI disclosure:** YouTube-এর নিয়ম অনুযায়ী বাস্তবসম্মত দেখতে **altered বা synthetic content** (যেমন AI-তে বানানো বাস্তব মানুষের মতো মুখ/কণ্ঠ, বাস্তব ঘটনার মতো দেখানো বানানো দৃশ্য) upload করার সময় disclosure দিতে হয়। শুধু script লেখা, আইডিয়া বা title-এ AI-এর সাহায্য নিলে সাধারণত disclosure লাগে না। বর্তমান নিয়ম দেখুন: [YouTube: Disclosing use of altered or synthetic content](https://support.google.com/youtube/answer/14328491)।
2. **মৌলিকতা আর monetization:** একই ধাঁচের, গণহারে তৈরি, কম মূল্যের AI content YouTube-এর "inauthentic/repetitive content" নীতির কারণে monetization হারাতে পারে। Claude-কে সহকারী হিসেবে ব্যবহার করুন; আপনার নিজের অভিজ্ঞতা, মতামত, demo আর কণ্ঠস্বরই channel-এর মূল্য।
3. **তথ্য যাচাই:** script-এর প্রতিটা তথ্য, সংখ্যা, দাম, command নিজে পরীক্ষা করুন। ভুল তথ্য channel-এর বিশ্বাসযোগ্যতা নষ্ট করে।
4. **Copyright:** অন্যের script, গান, ছবি, footage অনুমতি ছাড়া ব্যবহার করবেন না। Claude-কে অন্যের video হুবহু নকল করতে বলবেন না; অনুপ্রেরণা নিন, নিজের মতো বানান।
5. **ক্লিকবেইট নয়:** title/thumbnail যা প্রতিশ্রুতি দেয়, video-তে তা থাকতে হবে।
6. **Platform নীতি:** প্রতিটা platform-এর (YouTube, Facebook, TikTok, Instagram) AI আর sponsored content নীতি আলাদা; publish করার আগে দেখে নিন।

## ১২. একটা video-র সম্পূর্ণ checklist

```
□ আইডিয়া বাছাই (analytics + trend)
□ Research (source সহ, যাচাই করা)
□ Outline অনুমোদিত
□ Script + ৩টা hook বিকল্প
□ Title (১০টা থেকে ১টা) + thumbnail ধারণা
□ Record + edit (আপনি)
□ Description, chapters, tags, pinned comment
□ AI disclosure প্রয়োজন কিনা যাচাই
□ Shorts/Reels/post-এ রূপান্তর
□ Calendar-এ অবস্থা হালনাগাদ
□ ৭ দিন পর analytics দেখে শিক্ষা লিখে রাখা
```

---

## 🛠 Hands-on

1. "My YouTube Channel" project বানিয়ে channel-profile আর my-voice file দিন।
2. ২০টা আইডিয়া বের করে ৩টা বাছাই করুন।
3. একটা video-র outline → script → ১০টা title → description/chapters পুরো workflow চালান।
4. ওই script থেকে ৩টা Shorts আর ১টা Facebook post বানান।
5. আপনার channel-এর analytics CSV বিশ্লেষণ করিয়ে ৫টা সুপারিশ নিন।
6. `video-repurpose` skill বানিয়ে পরের video-তে ব্যবহার করুন।

## ✅ Checkpoint

- [ ] Content workflow-এর প্রতিটা ধাপে Claude কোথায় সাহায্য করে জানি।
- [ ] আমার channel-এর জন্য project আর অন্তত একটা skill আছে।
- [ ] আমার নিজের বলার ধরনে script লেখাতে পারি।
- [ ] এক video থেকে একাধিক platform-এর content বানাতে পারি।
- [ ] AI disclosure, মৌলিকতা আর copyright-এর নিয়ম জানি ও মানি।

**পরবর্তী:** [Course index-এ ফিরে যান](README.md)
