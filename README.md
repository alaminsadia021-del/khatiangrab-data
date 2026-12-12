# KhatianGrab Data — সারা বাংলাদেশের খতিয়ান ডেটা প্যাক

**KhatianGrab Data** — বাংলাদেশের সব উপজেলার খতিয়ান রেকর্ডের ডেটা প্যাক (নামজারি + সব জরিপ: CS / RS / SA / BS / DIARA / PETY / BRS / BDS)।

- **উপজেলা:** ৪৯৯টি (সারা বাংলাদেশ)
- **প্যাক:** ২,৩০৫টি (প্রতি প্যাক = ১ উপজেলা × ১ জরিপ)
- **মোট খতিয়ান রেকর্ড:** ৩,৩৭,৫৯,৪০৯টি
- **মোট আকার:** ~১.০ GiB
- **যাচাই:** প্রতিটা মৌজার রেকর্ড সংখ্যা সার্ভারের মোটের সঙ্গে মিলিয়ে যাচাই করা — অমিল ০, মিসিং মৌজা/প্যাক ০
- **উৎস:** [eporcha.tech](https://eporcha.tech)-এর পাবলিক খতিয়ান রেকর্ড
- **লাইসেন্স:** CC BY 4.0 (LICENSE দেখুন) — ব্যবহার করলে KhatianGrab-এর উল্লেখ আবশ্যক

## ডেটা কোথায়

প্যাক ফাইলগুলো রিপোজিটরির ফাইল হিসেবে নয়, **রিলিজ asset** হিসেবে আছে — বিভাগ অনুযায়ী ৮টি রিলিজ:

| বিভাগ | রিলিজ ট্যাগ |
|---|---|
| ঢাকা | `v1.0.0-dhaka` |
| চট্টগ্রাম | `v1.0.0-chittagong` |
| রাজশাহী | `v1.0.0-rajshahi` |
| খুলনা | `v1.0.0-khulna` |
| বরিশাল | `v1.0.0-barisal` |
| সিলেট | `v1.0.0-sylhet` |
| রংপুর | `v1.0.0-rangpur` |
| ময়মনসিংহ | `v1.0.0-mymensingh` |

## অ্যাপে বসানো

**Android (KhatianGrab অ্যাপ):** সেটিংস → ডেটা প্যাক বসাও → নিচের manifest লিংক বসান।

**Windows (KhatianGrab):** সেটিংস → ডেটা প্যাক বসাও → manifest লিংক বসান।

- **সারা দেশের manifest:**
  `https://github.com/alaminsadia021-del/khatiangrab-data/releases/download/v1.0.0-dhaka/KhatianGrab-Bangladesh-manifest.json`
- **বিভাগভিত্তিক manifest** (ফোনে শুধু দরকারি বিভাগ নামাতে):
  `https://github.com/alaminsadia021-del/khatiangrab-data/releases/download/v1.0.0-<division>/KhatianGrab-<Division>-manifest.json`

প্রতিটা manifest-এ প্যাকের লিংক, রেকর্ড সংখ্যা, আকার ও SHA-256 দেওয়া আছে — অ্যাপ নামানোর পর মিলিয়ে যাচাই করে।

## সার্ভারে ডেটা নেই এমন উপজেলা

২৭টি উপজেলায় eporcha সার্ভারেই কোনো ডেটা নেই (জরিপ-তালিকা খালি, সব জরিপে মৌজা ০) — এগুলো আমাদের বাদ নয়: বান্দরবান ৭টি, খাগড়াছড়ি ৯টি, রাঙ্গামাটি ৯টি (বরকল ছাড়া), কক্সবাজার ঈদগাঁও, সুনামগঞ্জ মধ্যনগর।

---

# KhatianGrab Data — All-Bangladesh Khatian Data Packs

Khatian records for all 499 upazilas of Bangladesh (Mutation + all surveys: CS / RS / SA / BS / DIARA / PETY / BRS / BDS).

- **Upazilas:** 499 (whole Bangladesh)
- **Packs:** 2,305 (one pack = one upazila × one survey)
- **Total khatian records:** 33,759,409
- **Total size:** ~1.0 GiB
- **Verification:** every mouza's record count checked against the server totals — 0 mismatches, 0 missing mouzas/packs
- **Source:** public khatian records from [eporcha.tech](https://eporcha.tech)
- **License:** CC BY 4.0 (see LICENSE) — attribution to KhatianGrab required

## Where the data lives

Pack files are **release assets**, not repo files — 8 releases, one per division (see the table above).

## Install in the app

**Android (KhatianGrab app):** Settings → Install data pack → paste a manifest link.
**Windows (KhatianGrab):** Settings → Install data pack → paste a manifest link.

- **Nationwide manifest:**
  `https://github.com/alaminsadia021-del/khatiangrab-data/releases/download/v1.0.0-dhaka/KhatianGrab-Bangladesh-manifest.json`
- **Per-division manifests:**
  `https://github.com/alaminsadia021-del/khatiangrab-data/releases/download/v1.0.0-<division>/KhatianGrab-<Division>-manifest.json`

Each manifest lists pack links, record counts, sizes and SHA-256 hashes — the app verifies after download.

## Upazilas with no data on the server

27 upazilas have no data on the eporcha server itself (empty survey list, 0 mouzas in all surveys) — not omitted by us: 7 in Bandarban, 9 in Khagrachhari, 9 in Rangamati (except Barkal), Eidgaon in Cox's Bazar, Madhyanagar in Sunamganj.
