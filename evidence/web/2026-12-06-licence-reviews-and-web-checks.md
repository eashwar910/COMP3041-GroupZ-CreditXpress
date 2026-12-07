# Licence, store reviews and website checks, 6 Dec 2026

Checks made on 6 Dec 2026. Store pages were viewed from Malaysia (gl=MY). Reviewer names are left out, following our anonymisation rule. Malay quotes have our translation in brackets.

## 1. Licence (primary source)

- **KPKT list of companies fully approved for online moneylending**, updated June 2026 ("Kemaskini 062026"), row 59: OPG CAPITAL HOLDINGS SDN. BHD., licence WL3337/07/01. Website: creditxpress.com.my. App: "CreditXpress" on Google Play and the Apple App Store. Screenshot: `evidence/licence/kpkt-online-lenders-list-062026-row59.png`. Source: https://www.kpkt.gov.my/kpkt/resources/user_1/MENGENAI%20KPKT/BORANG/BPWG/PPW/PPW_PEMBERIAN_DALAM_TALIAN/KK_SENARAI_PPW_DENGAN_KELULUSAN_MENJALANKAN_ONLINE_MONEYLENDING_03062026.pdf
  - Only the "CreditXpress" app is listed. **CreditXpress Plus is not named**, although the website's download buttons install Plus (see 2026-11-03 notes).
- **Kredikom.my** (unofficial; built from KPKT eMaps data as of 2 Dec 2026): licence WL3337/07/01-11/020227, valid until 2 Feb 2027. Operating address: **303-1-20, Krystal Point, Jalan Sultan Azlan Shah, 11900 Bayan Lepas**. Screenshot: `evidence/licence/kredikom-opg-capital-2026-12-02.png`.
- **Address mismatch:** both Play listings give **31-10-11 The CEO, Lebuh Nipah 5, 11950 Bayan Lepas**, which is not the address on KPKT's records.
- **Registration-number mismatch:**
  - The website gives SSM **201801018808 (1280824-T)**. Two business directories (CreditScan, CTOS) list that number under **MAGNIFICENT PARADE SDN. BHD.**, incorporated 21 May 2018.
  - The same directories list OPG Capital Holdings as **202101043135 (1443435-P)**, incorporated 17 Dec 2021. That matches the CreditXpress Plus policy.
  - These are secondary sources. A paid SSM e-Info search would settle it.
- The website now shows an **Advertising Permit WP3337/07/01-2/020227** in its Legal section.

## 2. iOS app (re-check by group member, 6 Dec)

- Tapping "Licensed in Malaysia" still leads to the login page. "Contact us" does the same.
- **The location prompt and the App Tracking Transparency ("allow tracking") prompt both appear as soon as the home screen loads, before sign-in.** In Part 1, Issue A was recorded on Android only.
- **Screenshots taken 6 Dec, 18:33–18:34, fresh install:** `evidence/ios/fig10-ios-tracking-prompt-before-signin.png` and `evidence/ios/fig11-ios-location-prompt-home-before-signin.png`.
  - Fig 10: the ATT prompt appears over the launch screen. Purposes given: "app-install attribution, advertising measurement, fraud prevention, and service analytics" (IDFA).
  - Fig 11: the location prompt appears over the home screen ("Welcome CreditXpress"), with "Precise: On" by default. Text: "When users use this application to determine if they are within our service area, they only obtain location information. When you close our application, we will no longer have your location information." This contradicts the website policy, which says location is uploaded to the server.
  - The Fig 11 map shows the capture location (UNM campus). It is fine for coursework, but crop it before any public posting.

## 3. Website changes since 2 Nov

Screenshots: `evidence/web/homepage-*-2026-12-06.png`.

- **Hero:** a new "Estimate Your Loan" calculator labelled "max 18% APR". Its default is RM10,000 over 60 days at a daily rate of 0.05%, total profit RM300, total payable RM10,300. The calculator shows the daily rate, not the APR. The 18% appears only as small grey text under the title.
- **Social-proof claims:**
  - "4.7★ Play Store · 10K+ reviews".
  - "Trusted by 10K+ Malaysians on Google Play".
  - "Average rating from 10K+ verified Malaysian borrowers on Google Play. We didn't pay for those."
  - Neither Play listing has anywhere near 10K reviews (1.44K and 2.06K; see section 4).
- **"When life can't wait, we move fast"** and the "Medical Emergency" card are unchanged. FAQ: "About 5 minutes" to apply. Steps: "Most applications get a decision in under 5 minutes."
- **FAQ terms still say RM500–RM20,000 over 30–91 days.** The Play listing for CreditXpress now says RM500–RM10,000 over 91–120 days.
- **Legal section:**
  - "Request data export or deletion any time via support". The website privacy policy's rights section lists only access, correction and restriction.
  - "The right to file a complaint with KPKT, our regulator". A complaint route is shown again, though not the step-by-step box removed in October.
  - Hotline 011-6993 6134.

## 4. Store listings

| Listing | 2 Nov 2026 | 6 Dec 2026 |
|---|---|---|
| App Store, CreditXpress (id6756348160) | 953 ratings, 4.6 | **1.9K ratings**, 4.6 |
| Play, CreditXpress (`com.citibank.cimb.bsn`) | "0+" downloads | **10K+ downloads, 1.44K reviews**, 4.7; updated 4 Nov |
| Play, CreditXpress Plus (`com.deutsche.pnb.cagaran`) | 10K+, 875 reviews | **50K+, 2.06K reviews**, 4.7; updated 27 Nov |

- Finmart recorded the iOS app at 2.8★ from 20 reviews in July 2026.

### CreditXpress Play listing (`com.citibank.cimb.bsn`) description

- Calls itself "personal financial information and **loan-matching services**", not a lender.
- Terms: RM500–10,000, 91–120 days, APR 18%, daily rate 0.05%, fees RM0.
- **Worked example uses the wrong formula:** "1,000 RM × 0.05% × (91 / 365) = 45.50 RM".
  - As written, the formula gives RM0.12.
  - RM45.50 is 1,000 × 0.05% × 91, so the "/365" belongs to an annual-rate formula.
  - Even RM45.50 does not match 18% APR: at 18% a year, 91 days costs RM44.88, which is the figure in the 2 Nov version.
- Privacy: "will never be shared with third parties **without your consent**". The website policy says "never share", with no condition.

### CreditXpress Plus Play listing description

- Daily rate 0.049315%. Processing, service, late and other fees all RM0.
- Example: RM10,000 utilised over 91 days gives RM448.77 interest.
- Support is a Gmail address (opgcapital3@gmail.com).

## 5. Reviews

**Method:**
- Play: we opened "See all reviews", sorted by "Most relevant" (the default), and loaded as many as would load: 136 for Plus and 81 for CreditXpress.
- App Store: the web page shows 10 reviews. The App Store review feed returned no entries.
- Reviews are self-selected and unverified, and "Most relevant" is not a random sample.

**Star distribution of the reviews loaded:**
- **Plus (136):** 95 five-star, 8 four-star, 5 three-star, 1 two-star, 27 one-star.
- **CreditXpress (81):** 58 five-star, 4 four-star, 3 three-star, 4 two-star, 12 one-star.

**No developer replies** appeared in the reviews loaded.

### Themes in the 1–3★ reviews

**Collection pressure:**
- CreditXpress, 2 Dec, 1★: calls "dozens of times a day", continuing after the borrower gave a repayment date; "siap ugut bagai" [even threats]; "done report to KPKT".
- Plus, 19 Nov, 1★: "interest tinggi belum sampai date bayar call dari pagi sampai malam tak henti" [high interest; before the due date, calls from morning to night non-stop].
- CreditXpress, 21 Nov, 3★: "It gives money but do remember this is online Loan App and you may get extortion".

**Permissions and data:**
- App Store, 17 Oct, 1★: the iOS app "wants you to allow access to your gallery, locations and also your CONTACTS"; "hidden charges".
- Plus, 11 Oct, 1★: "Apps ni minta kebenaran access segala maklumat dalam fon" [this app asks for permission to access everything on the phone].
- Plus, 10 Nov, 1★: "Only collect data... Not approve loan... Access semua data dalam phone" [access to all data on the phone].
- Several reviews (Plus, 30 Oct, 17 Nov, 1 Dec, 3 Dec): data collected but no loan offered.

**Money sent without acceptance:**
- Plus, 30 Oct, 1★: "I had applied for loan but didn not accept the offer. I got money transacted in my tng automatically". The reviewer says the CreditXpress app would not open on their device and support did not respond.
- CreditXpress, 14 Nov, 1★: "duit x masuk akaun tp dah ada trikh kena bayar" [the money hasn't reached my account but there is already a repayment date].

**Support unreachable:**
- App Store, 17 Sept, 1★: approved but pending for two weeks; WhatsApp messages only show the double tick; email unanswered.
- Plus, 26 Aug, 1★: approved on 24 Aug, no money, customer service did not respond.
- CreditXpress, 16 Nov, 5★: the reviewer suspects the support chat is an AI.

**Limits cut after repayment:**
- Several reviews say the limit fell after on-time repayment, for example a promised RM900 that became RM200, or RM400 that became RM80.

**"Ah Long" / loan shark** (Plus, 14 Oct, 24 Oct, 29 Oct): "Ah Long punya loan... cekik darah" [a loan shark's loan... bleeds you dry].

### 5★ pattern (observation only)

- The 5★ reviews are short: 65 characters on average for Plus.
- One wording appears on both stores:
  - App Store, 18 Sept: "RM1500 credited to my bank account today… The approval process is fully automated and seamless. No manual waiting delays."
  - Plus on Play, 29 Sept: "rm1500 credited to my bank acc today… The approval process is fully automated and seamless. No manual waiting…"
- This does not prove the reviews are fake. Report it as a pattern only.

## 6. Public statements and discussion

- We found **no Reddit, Lowyat, X/Twitter or GitHub threads** about CreditXpress or OPG Capital.
- The only company statements are its own website, blog and store descriptions.
- JomBanding has 3 reviews (3.3★), and one notes that the website's claimed review count cannot be found.
- Malaysian precedent: in 2020 the Personal Data Protection Department opened investigations under PDPA s.5 into unlicensed loan apps that copied contacts, call logs and location (MyCERT advisory MA-797.122020, 28 Dec 2020).

## 7. Wider scan, 7 Dec 2026

Searched for lawsuits, regulator action, news, complaints and legal context.

**Nothing found naming the company or app:**
- No court cases, KPKT or PDP enforcement actions, or news reports about OPG Capital Holdings or CreditXpress.
- No search result for "Magnificent Parade Sdn Bhd" beyond the CreditScan and CTOS entries already noted. The registration mismatch still needs a paid SSM e-Info search.

**Third-party listings disagree:**
- Finmart gives support number +604-611 0083. The website gives 011-6993 6134.
- JomBanding labels the lender "Licensed BNM", which is wrong: moneylenders are licensed by KPKT.

**The company's own blog** warns that scammers impersonate CreditXpress by phone, SMS and WhatsApp (https://creditxpress.com.my/blog/verify-genuine-creditxpress-call-message-malaysia). This is relevant to how much weight the collection-call reviews can carry.

**Legal context:**
- **Moneylenders Act 1951 (Act 400), s.29B, "Harassment or intimidation, etc. of borrower"** (read on LawPlayer, a mirror of the text as at 1 Jan 2006; the official AGC text was not reached):
  - (1) An offence for a moneylender, personally or through anyone acting for it, to harass or intimidate a borrower, **a member of the borrower's family or any person connected with the borrower**, or to watch or beset their home, workplace or place where wages are received.
  - (2) An offence for anyone acting on the lender's behalf to do the same. (3) Causing hurt carries imprisonment and whipping.
  - (4) Harassment includes "the making of statements, sounds or gestures". (5) It is judged by whether "a reasonable person... would be offended". Phone calls are not named, but (4) arguably covers them.
  - **Penalty:** the 2006 text gives up to RM100,000 or 15 months. Later text gives RM50,000–250,000, up to 3 years, or both, with whipping (caning) for repeat offences. This is confirmed by Deputy Minister Aiman Athirah Sabu in the Dewan Rakyat (The Vibes, 5 Nov 2025). Use the later figures if citing a penalty.
- **The Star / Bernama, 26 July 2023, "When licensed moneylenders operate like ah long"** (read in full):
  - The KL Consumer Safety Association reports "over 200 complaints a month" and more than 5,000 since 2012. These are the association's own figures and are internally inconsistent.
  - Alleged conduct: interest above the cap, threats, visits to homes and workplaces, keeping ATM and identity cards, blank forms, no copy of the agreement.
  - **No mention of apps or online lending.**
- **Borneo Post, 15 Oct 2019** (read in full): written parliamentary reply from Minister Zuraida Kamaruddin. 305 complaints from 1 Jan to 31 Aug 2019, of which 17 were about high interest, and "no complaint was recorded for harassing or intimidating borrowers". This suggests harassment by licensed lenders is under-reported to KPKT, or was rare in 2019. Old data.
- Consumer Credit Act 2025 (Act 873): in force 1 March 2026, regulator SKP. Debt collection is a credit service needing registration. KPKT stays the moneylender regulator in Phase I.
- PDPA (Amendment) Act 2024: breach notification in force 1 June 2025. We found no JPDP action against loan apps since the 2020 MyCERT advisory.
- Google Play: Malaysia is not on the list of countries with extra personal-loan documentation rules (India, Indonesia, Philippines, Pakistan, Thailand and others). Not confirmed against the full country list.
