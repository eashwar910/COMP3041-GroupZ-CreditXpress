# 6 Recommendations for Improving Ethical Standing

Credit Xpress does not need to abandon alternative lending to improve its ethical standing. As Sections 3 and 4 show, the problem is not that the service lends to people without payslips, but how it collects data, presents loan terms, and maintains its public documents. Following the framework in Section 4.6, these recommendations set a deontological floor first: no data should be taken from people who have not been told and cannot refuse, and borrowers should not be treated merely as a means to conversion. Above that floor, utilitarian reasoning guides how to keep credit accessible for gig workers and market sellers while reducing harm to borrowers, their households, and non-users.

---

## 6.1 Drop Address-Book Collection and Require Consent for Emergency Contacts

**Addresses:** Issue 1 (Clauses 1.03, 3.12, 3.13)

Credit Xpress should remove whole-address-book collection from its scoring model and strip the contacts permission from both the Android and iOS apps, including CreditXpress Plus. As noted in Section 5.4, credit scoring and borrower recovery are two different functions and should be handled separately:

* **For credit scoring:** Use only the borrower's own data, collected with their explicit consent. Financial SMS, e-wallet statements, or past repayment history can support scoring without pulling in third-party contact lists.
* **For borrower recovery:** Keep a single named emergency contact entered manually by the borrower. Once submitted, the system should send an automated SMS to that person explaining why their number was given and providing a simple opt-out link to delete their record immediately.
* **For retention and deletion:** State how long each type of data is kept and delete it once it is no longer needed. The website promises that users can "request data export or deletion any time via support" (Credit Xpress, 2026c), but the privacy policy gives a deletion right only for children's data (Credit Xpress, 2026a). The policy should match the promise, or the promise should be removed.

**Ethical grounding:** Under deontology (Section 4.5), taking data from unconsenting third parties violates the humanity formula and fails the universalisability test, even if no harassment takes place. Requiring notice and an opt-out for one emergency contact sets that deontological floor. Under rule utilitarianism (Section 4.4), ending bulk contact harvesting removes the risk of debt-collection pressure on friends and family (Akanji, Egele and Stringhini, 2026). It also brings the app in line with Google's personal-loan policy (Google, 2026) and the consent and notice principles of Malaysia's Personal Data Protection Act 2010 (ss. 6–7), without cutting off access for borrowers who lack payslips.

---

## 6.2 Show Accurate Pricing and Consistent Terms Before Application

**Addresses:** Issue 2 (Clauses 1.06, 6.07)

The home screen [Figure 5] should display the maximum Annual Percentage Rate (APR) calculated on the reducing balance, right next to the daily rate, along with total repayment and any fees or stamp duty. Credit Xpress should also audit its app, website, and store listings so that every channel states the same loan tenure, maximum amount, and product name. The "annualized 18%" claim should be corrected or removed unless the instalment maths actually stays within KPKT's 18% cap (Section 3.2), and the Play listing's worked example, whose formula does not produce its own stated result, should be fixed. Finally, the terms should let borrowers read the full Moneylending Agreement and cancel without penalty before any funds are disbursed.

**Ethical grounding:** Deontology requires respecting the borrower's rational agency. A borrower cannot give informed consent if the real cost is hidden until after cancellation is barred (Credit Xpress, 2026b). Utilitarianism supports the same change. Hiding the APR may improve short-term conversion, but the resulting debt distress harms borrowers and their households (Section 2) and weakens trust in licensed Malaysian lenders. Showing the APR on the home screen also meets Apple's disclosure rule (Apple, 2026, 3.2.2(ix)) and lets borrowers compare offers fairly.

---

## 6.3 Move Permission Prompts Into Context and Ask Only Once

**Addresses:** Issue 3 (Clauses 1.02, 3.12, 1.06)

On Android, developers should stop triggering the approximate-location and notification prompts on first launch and when leaving the login page [Figures 1–4]. Instead, the app should ask for approximate location only when a user actively starts a loan application, with a short explanation limited to the purpose that actually applies at that moment (confirming Malaysia service-region eligibility). If the user says no, the app should degrade gracefully and let them keep browsing loan terms and FAQs, rather than repeating the prompt on an unrelated action and triggering Android's permanent denial state (Android Developers, 2026).

On iOS, the same rule applies, and two further changes are needed. The app should not ask for the advertising identifier before a user has an account, since "app-install attribution" and "advertising measurement" serve the lender, not the applicant [Figure 10]. It should also default to approximate location, and its prompt text must match the privacy policy. The current prompt says "When you close our application, we will no longer have your location information" [Figure 11], while the policy says location is uploaded to the company's servers (Credit Xpress, 2026a).

**Ethical grounding:** From a deontological view, re-asking a user who just backed out of sign-in treats their refusal as an obstacle to wear down rather than a choice to respect. From a utilitarian view, delaying the request until after loan terms are visible still lets the lender screen out overseas applicants (Google, 2026), while protecting vulnerable users, such as someone borrowing for a medical emergency (Credit Xpress, 2026c), from feeling pressured into sharing scoring data before they can judge the product. Deontology also requires the prompt to be truthful: consent given on the strength of a statement that understates collection is not informed consent.

---

## 6.4 Remove the WhatsApp Barrier and Open Licence and Support Pre-Sign-In

**Addresses:** Issue 4 (Clauses 1.06, 1.07)

Credit Xpress should make two changes to the screens before sign-in:

1. **Make verification and support public:** Tapping the "Licensed in Malaysia" badge [Figure 6] should open a screen showing Opg Capital Holdings' KPKT licence number (`WL3337/07/01-11/020227`), expiry date, and a link to verify it. Tapping the support icon should show contact details and FAQs without asking for a phone number. The company should also make sure a complaint route is reachable before sign-in. An earlier version of the website had a "How to Resolve a Dispute" box explaining how to complain to KPKT, which was removed between 12 October and 2 November (Section 3.4). The later website capture has a "File a Complaint" link in the footer (Credit Xpress, 2026c). Privacy complaints should also be directed to the Personal Data Protection Commissioner, since KPKT regulates lending only.
2. **Publish one checkable identity:** Use the same company name, registration number, address and licensed app names on the website, the stores and the KPKT record. KPKT's list names only the "CreditXpress" app (KPKT, 2026), yet the website sends users to CreditXpress Plus, so the company should either have Plus approved by name or stop distributing it.
3. **Add non-WhatsApp login options:** Offer standard SMS OTP and email sign-in alongside WhatsApp OTP [Figure 4] on both Android and iOS so users without WhatsApp are not locked out of applying or asking questions.

**Ethical grounding:** Letting users check the licence and reach support before signing in satisfies deontology by allowing them to verify the lender before handing over personal data. Adding SMS OTP satisfies utilitarianism and Clause 1.07 by widening access for the excluded minority without losing the fraud-prevention benefits of OTP verification.

---

## 6.5 Review and Version-Control Privacy Policies Like Software

**Addresses:** Issue 5 (Clauses 3.10, 6.08)

To stop broken links, contradictions, and platform-mismatched text from reaching users, Credit Xpress's engineering and legal teams should treat privacy policies and terms as version-controlled artefacts:

* **Maintain platform-specific policies:** Keep separate, reviewed policies for Android, iOS, and CreditXpress Plus so iOS users are not shown "Android runtime permissions" [Figure 8] and each document matches what that build actually collects.
* **Run pre-release checks:** Add a mandatory QA check before every store update to confirm that data-processing domains do not return 404 errors, company registration numbers (`201801018808` vs `202101043135`) and office addresses match across channels, and contradictory statements on contact storage (Credit Xpress, 2026a) are fixed.
* **Update effective dates on edits:** Change the policy's effective date and notify users whenever material terms or data-processing domains are edited, following section 11 of the store-linked policy (Credit Xpress, 2026d). The website policy reserves the right to change the policy "without notice" (Credit Xpress, 2026a), which conflicts with the notice promised in section 11.
* **Check public claims against the policy:** Before release, compare website promises such as deletion on request and data "used only for loan processing" with what the privacy policy actually allows. The same applies to claims about the stores: the website claims "10K+ reviews" on Google Play, which neither listing supports.

**Ethical grounding:** Under deontology, valid consent is not possible when the document a user relies on is wrong or contradicts itself. Under rule utilitarianism, putting a proper review process in place fulfils engineers' post-release duties under Clauses 3.10 and 6.08, and helps ensure that internal concerns raised under Clause 6.12 result in documented fixes rather than silent edits.

---

## 6.6 Set Collection Rules That Respect Borrowers

**Addresses:** Store-review evidence of collection pressure (Section 2); Issue 1 (Clauses 1.03, 3.12)

Store reviews describe calls "dozens of times a day", threats, and calls before the due date (OPG Capital Holdings, 2026b, 2026c). These accounts are unverified, but the collection system the developers build should make that conduct hard, not just forbidden:

* **Limit contact:** No calls before the due date, a stated maximum number of calls a day, and no contact outside reasonable hours.
* **Limit who is contacted:** Only the borrower and a consenting emergency contact, never anyone else drawn from the device.
* **Log and review:** Record every collection contact so complaints can be checked, and reply to complaints in public reviews.

**Ethical grounding:** Section 29B of the Moneylenders Act 1951 already makes it an offence to harass or intimidate a borrower, their family or anyone connected with them. Deontology adds that a borrower in arrears is still an end in themselves, not a debt to be extracted by pressure. Rule utilitarianism supports the same limits, because aggressive collection by licensed apps erodes the trust that separates them from illegal lenders, which reviewers who call this app an "Ah Long" show is already happening.

---

## 6.7 Close the Regulatory Gap

**Addresses:** Issue 1 (Clauses 3.12, 3.13); Issue 4 (Clause 1.06); the regulatory comparison in Section 1.1

The recommendations above are for the company. Several issues persist, though, because no outside rule in Malaysia stops them:

* **KPKT:** Publish permission limits for approved online lenders, following the Philippine and Indian rules (NPC, 2020; RBI, 2022): no access to contact lists, call logs or files, and location requested once, at application. List every app name an approved lender may distribute, so a borrower can check a sister app such as CreditXpress Plus.
* **The Personal Data Protection Commissioner:** Issue guidance on the data of non-users in loan apps, since the PDPA's consent and notice principles (ss. 6–7) assume the data subject is the user.
* **Google and Apple:** Treat a personal-loan app that declares Contacts as collected as a policy breach to check, since Google already bans the permission (Google, 2026). Review package names that use the names of banks unconnected to the developer.

**Ethical grounding:** This follows the rule-utilitarian argument in Section 4. The question is what should be allowed for every lender, not only this one, and licences do not guarantee compliance (Akanji, Egele and Stringhini, 2026). A clear rule protects contacts without depending on each engineer raising a concern under Clause 6.12.

---

## 6.8 Summary of Recommendations

| Recommendation | Target Issue & Clauses | Ethical Grounding | Concrete Action |
|---|---|---|---|
| **6.1** Drop address-book collection; add contact opt-out | Issue 1 (1.03, 3.12, 3.13) | Deontological floor (consent); Rule utilitarianism (prevent harassment) | Remove contacts permission; score using borrower's own data; notify single emergency contact with opt-out; state a retention period; align the deletion promise with the policy. |
| **6.2** Show true APR and unify terms pre-application | Issue 2 (1.06, 6.07) | Deontology (rational agency); Utilitarianism (prevent debt distress) | Display reducing-balance APR and fees on home screen; align tenures across channels; allow pre-disbursement cancellation. |
| **6.3** Context-driven, single-attempt, truthful permissions | Issue 3 (1.02, 3.12, 1.06) | Deontology (respect refusal, informed consent); Utilitarianism (protect vulnerable users) | Move location prompt to application start; degrade gracefully on denial; no tracking request before sign-in; approximate location by default; prompt text that matches the policy. |
| **6.4** Pre-sign-in licence/support, one identity and SMS OTP | Issue 4 (1.06, 1.07) | Deontology (transparency); Utilitarianism (widen access) | Link licence badge to KPKT details; open support before login; use one company identity and licensed app name everywhere; add SMS/email OTP; confirm the complaint route works before sign-in. |
| **6.5** Version-controlled policy QA and change logs | Issue 5 (3.10, 6.08) | Deontology (valid consent); Rule utilitarianism (accountability) | Separate iOS/Android policies; run pre-release checks on URLs and registration numbers; update effective dates on edits; check website claims and details against the policy. |
| **6.6** Collection rules that respect borrowers | Review evidence; Issue 1 (1.03, 3.12) | Deontology (borrower as an end); Rule utilitarianism (trust in licensed lending) | Cap call frequency; no calls before the due date; contact only the borrower and a consenting emergency contact; log contacts and answer complaints. |
| **6.7** Close the regulatory gap | Issues 1, 4 (3.12, 3.13, 1.06) | Rule utilitarianism (a rule for every lender) | KPKT permission limits like the NPC and RBI rules; list all licensed app names; JPDP guidance on non-users' data; store enforcement of the contacts ban and bank-name package IDs. |
