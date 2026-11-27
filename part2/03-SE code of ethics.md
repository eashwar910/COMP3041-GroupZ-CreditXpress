
# 3 Software Engineering Code of Ethics Analysis – Credit Xpress

We test each issue against the ACM/IEEE Software Engineering Code of Ethics (ACM/IEEE-CS, 1999). We use one rule for verdicts across all five issues:

- **Diverges:** the information a user sees where they decide is wrong or contradictory, or a group of people is shut out entirely.
- **Partially meets:** the information is correct and available, but placed or timed so that a user is unlikely to use it.
- **Meets:** Satisfies all the codes and neither of the above applies.

---

## 3.1 Issue 1: Data About People Who Never Agreed to It

**Clauses:** 3.12 (respect the privacy of "those who will be affected"), 3.13 (use only data "derived by ethical and lawful means" and only "in ways properly authorized"), 1.03 (approve software only if it does not "diminish privacy").

**Claim:** The design diverges from Clauses 3.12, 3.13 and 1.03 because it takes data from people who have no relationship with the lender and no way to object.

**Evidence:**
- Both store privacy declarations list Contacts as collected (OPG Capital Holdings, 2026a, 2026b).
- The website policy describes collecting the whole address book (Credit Xpress, 2026a).
- The in-app policy lets the company take emergency-contact names and numbers [Figure 9].
- The store-linked policy covers contacts only if a particular app version requests them (Credit Xpress, 2026d).
- The policy for the sister app, CreditXpress Plus, which the website's download buttons now install, lists "contact-directory information, including contact names, phone numbers and available creation or addition dates" (Credit Xpress, 2026e).
- None of these documents describes a way for a contact to be told or to refuse.
- Google bans personal-loan apps from reading contacts (Google, 2026).
- Research on Android loan apps in general links this kind of data to pressure on borrowers' friends and family (Akanji, Egele and Stringhini, 2026).

**Reasoning:**

Clause 3.12 asks engineers to respect the privacy of "those who will be affected by that software". Contacts are affected but never install the app, so they are the clearest case the clause was written for.

Clause 3.13 has two tests. The first is that data must be "derived by ethical and lawful means". Reading contacts breaks Google's policy, and Malaysia's Personal Data Protection Act 2010 requires the data subject's consent (s.6) and notice to that person (s.7). A contact receives neither, as far as the documents show. We have not taken legal advice, so we treat the legal point as an open question, not a finding. The second test is that data must be used only "in ways properly authorized". A borrower can authorise use of their own data, but not their sister's phone number.

Clause 1.03 asks engineers to approve software only if it does not "diminish privacy". Approving a build that adds non-users to a scoring database, without their knowledge, fails that test.

**Counterpoint:**

An emergency contact is a normal feature, and lenders can reasonably want a way to reach a borrower who changes number. The store-linked policy refers to "explicit consent". We found no evidence of harassment and did not test for it.

We also cannot tell from outside whether either app requests the banned contacts permission or only collects names through the emergency-contact form. The divergence is therefore about design and documentation, not about proven misuse.

**Verdict:** Diverges

The decisive point is that the people whose data is collected have no say at any stage. The borrower's agreement covers the borrower's own data and nothing more. The concern arises at collection, so it stands even though we found no misuse. Section 3.5 deals separately with the fact that the documents disagree. This verdict rests only on the missing route for contacts to be told or to refuse.

---

## 3.2 Issue 2: How the Price and Terms Are Presented

**Clauses:** 1.06 (be fair and avoid deception in statements about software), 6.07 (be accurate, avoiding claims that are "misleading" or "doubtful").

**Claim:** The pricing presentation diverges from Clauses 1.06 and 6.07. The rate shown where a borrower decides does not match the "18%" the lender advertises.

**Evidence:**
- The app home screen shows "Daily rate 0.05%" and no APR [Figure 5].
- The stores and website state an 18% maximum APR (OPG Capital Holdings, 2026a, 2026b; Credit Xpress, 2026c).
- The website FAQ says "Daily rate: 0.05% (annualized 18%, KPKT legal cap)" and gives the example "RM10,000 over 91 days = RM455 total profit", repaid in "3-6 flexible installments" (Credit Xpress, 2026c).
- Apple requires loan apps to disclose the maximum APR (Apple, 2026), and its listing does.
- Tenure is "up to 91 days" in the app, "30 to 91 days" on the website, and 91 to 273 days in both stores. The website's download buttons now install CreditXpress Plus, a credit line of 91 to 365 days that the website's terms do not describe.
- The terms bar cancellation after submission and say only that interest is "as stated in the Moneylending Agreement" (Credit Xpress, 2026b).

**Reasoning:**

0.05% a day is 18.25% a year as simple interest, and about 20.0% if it compounds. Neither is 18%, so the website's "annualized 18%" is wrong on its own figures.

The worked example shows that interest is charged on the original RM10,000 for the full 91 days (RM10,000 × 0.05% × 91 = RM455). The borrower repays in instalments, though, so they have the full sum for only part of that time. Annualised on the money actually outstanding, the example costs about 27% APR with three instalments and 31% with six. Malaysian lending caps may be calculated on a flat basis, which would make the gap smaller. We have not confirmed which basis applies. Either way, a label of "18% APR" does not describe the example the lender itself gives.

Under Clause 6.07 the test is whether a claim is misleading, not only whether it is false. A daily rate of 0.05% looks small, and the one figure that would let a borrower compare it, the APR, is missing from the screen where they decide.

The channels also give four versions of the tenure. Clause 1.06 asks for fairness in public statements, and a borrower who compares channels cannot tell which offer applies.

**Counterpoint:**

Quoting a daily rate is common in short-term lending. The Moneylending Agreement may state a compliant APR and resolve the tenure question. Our plan for Part 2 was to sign up and record that agreement, but we did not do it. <!-- TODO: say why the sign-up step was not done --> We saw the home screen on 29 October only, and it may have changed since.

**Verdict:** Diverges

This is a divergence, not a partial one, because the advertised figure is inconsistent with the lender's own rate and example. The problem is not just that a correct figure is shown in the wrong place. The APR disclosure in the stores is a point in the lender's favour, but it repeats the 18% figure that the arithmetic does not support.

---

## 3.3 Issue 3: Location Requested Before Any Terms Are Visible (Android)

**Clauses:** 3.12 (respect privacy), 1.02 (moderate the interests of the engineer, employer and users with the public good).

**Claim:** The Android location prompts partly meet Clauses 3.12 and 1.02. The purpose is legitimate, but the timing and the repetition do not respect the user's choice.

**Evidence:**
- On Android the approximate-location prompt fires straight after the disclosure statement, and fires again on leaving the login page [Figures 1–4].
- Android's guidance treats more than one Deny as a permanent denial (Android Developers, 2026).
- A person who refuses twice has used every request the operating system allows before seeing any loan terms.
- The website policy says location is used "for risk assessment and scoring" (Credit Xpress, 2026a).
- We did not retest on iOS, which was step 3 of our Part 2 plan, so we cannot say whether iOS behaves the same way.

**Reasoning:**

A Malaysia-only lender has a reason to check location, and approximate location is not banned for loan apps (Google, 2026).

Clause 3.12 is about respect, though, and respect includes timing. Asking before the user can judge the lender, and using up the user's only chances to say no, treats refusal as something to wear down.

Clause 1.02 asks engineers to balance the employer's interest with the users'. Collecting permission before the user has committed favours the lender's conversion rate, and the cost falls on the user. The website's first example use is a "Medical Emergency" (Credit Xpress, 2026c). A user in that position is the least likely to refuse a prompt that stands between them and the loan.

**Counterpoint:**

Early checks can reduce wasted applications and screen out overseas users. Android prompts are a platform convention, and the repeat on leaving the login page may be a bug, not a strategy. We could not see why it fires.

The harm at this stage is to the user's choice, not their money.

**Verdict:** Partially meets

The collection itself is justified. What fails is the timing. Under our rule this is partial: the request is for a legitimate purpose and the information is not false, but it is placed where the user can least afford to refuse. Because we cannot show that the repeat is intentional, we do not treat it as a divergence.

---

## 3.4 Issue 4: Licence and Support Only Behind a WhatsApp Sign-In

**Clauses:** 1.07 (consider "factors that can diminish access to the benefits of software"), 1.06 (be fair and avoid deception in public statements).

**Claim:** The sign-in design diverges from Clause 1.07 because it shuts out people without WhatsApp. It partly meets Clause 1.06, because the licence claim cannot be checked in the app but can be checked elsewhere.

**Evidence:**
- The only sign-in route is a WhatsApp number and OTP [Figure 4].
- On iOS the app displays "Licensed in Malaysia" but the licence cannot be opened without signing in [Figure 6].
- Inside the app, support is reachable only after sign-in [Figure 6].
- The licence number is available on the website (Credit Xpress, 2026c).
- Between 12 October and 2 November the website removed its "How to Resolve a Dispute" box, which had explained how to file a complaint with KPKT. That weakens the website as an alternative route to support.

**Reasoning:**

Clause 1.07 asks engineers to consider "factors that can diminish access to the benefits of software". A single-channel sign-in is one such factor, and people without WhatsApp cannot apply or ask a question at all.

Clause 1.06 asks for fairness in public statements. The "Licensed in Malaysia" badge is true, but it builds credibility while giving the user no way to test it in the app. That matters in a market where illegal loan apps are a known risk.

**Counterpoint:**

WhatsApp is common in Malaysia, and OTP verification limits fraud and duplicate accounts. <!-- TODO: cite a WhatsApp usage figure for Malaysia, or keep this unquantified --> The licence can be checked on the website, so a careful user has another route.

We did not test whether support answers promptly after sign-in. The exclusion affects a minority, but the Code asks us to consider the least empowered, not the typical user.

**Verdict:** Diverges on 1.07; partially meets 1.06

These two parts follow the same rule as Issues 2 and 3. The licence claim is correct and can be checked elsewhere, so it is a partial failure, like Issue 3. The sign-in shuts out one group entirely, which is a divergence however small the group. The fraud benefit of OTP does not need WhatsApp specifically, since SMS OTP would do the same.

---

## 3.5 Issue 5: Privacy Documents That Are Not Reviewed or Corrected

**Clauses:** 3.10 ("ensure adequate testing, debugging, and review of software and related documents"), 6.08 ("take responsibility for detecting, correcting, and reporting errors in software and associated documents").

**Claim:** The privacy documents diverge from Clauses 3.10 and 6.08. They contain errors that adequate review would have caught, and they were edited without being corrected.

**Evidence:**
- The iOS policy refers to "Android runtime permissions" [Figure 8]. The App Store and Play copies checked on 3 November are word-for-word identical and still say it.
- The website policy says contact data "will not be stored, shared, or transmitted" and also that it "will be uploaded to CreditXpress's servers" (Credit Xpress, 2026a).
- Between 29 October and 3 November the app policy's data domain was changed throughout, from a domain that returns 404 to "malasia.creditxpress.com.my". The effective date stayed "August 6, 2026", even though the policy's own section 11 promises notice of material changes (Credit Xpress, 2026d).
- The CreditXpress Plus policy gives the operator's company registration number as 202101043135. The website and terms give 201801018808 for the same company name (Credit Xpress, 2026c, 2026e).

**Reasoning:**

Clause 3.10 includes "related documents" in the review duty. Privacy policies are the documents users rely on to give consent, and a policy that contradicts itself cannot support the authorisation that Clause 3.13 requires.

Clause 6.08 is about correcting errors, and the domain edit is the clearest evidence. Someone edited the policy, so it was being maintained. Yet the Android reference and the self-contradiction were left in place, and no new effective date was given. The errors were not just overlooked. They survived an edit.

Issue 1 assesses whether contacts are collected. This issue assesses only whether the documents are reviewed and corrected, so the contact contradiction is not counted twice.

**Counterpoint:**

Copied templates are a common cause of errors like these, and they do not prove bad faith. The two registration numbers may be a typing error rather than two companies, and only a paid company search would settle it.

Developers may not own the policy text, since legal or product staff may write it. The Code still reaches them under 3.10, but responsibility is shared.

**Verdict:** Diverges

The documents are wrong where users read them before consenting, which meets our rule for divergence. The edit that left the errors in place shows a failure to correct them, not just to catch them. Our evidence covers 29 October to 3 November, so we claim only that the errors survived one revision, not that they persisted for months.

---

## 3.6 Where the System Meets the Code

A fair assessment also records what the app does well.

- Credit Xpress holds a KPKT moneylending licence, WL3337/07/01-11/020227 (Credit Xpress, 2026c). Holding the licence fits Clause 6.06 on obeying laws governing the work, although Issue 2 leaves open whether the rate stays within the cap.
- The store listings disclose a maximum APR, as Apple requires (Apple, 2026). Issue 2 questions the figure, but the disclosure exists.
- The store-linked privacy policy asks for "explicit consent" before reading contacts (Credit Xpress, 2026d). That is the authorisation Clause 3.13 asks for, at least for the borrower's own data.
- Credit-report checks and approximate-location screening are lawful and normal.
- Alternative data also lets the service reach gig workers and market sellers who have no payslips, which is the kind of access Clause 1.07 encourages.

The criticism is not that the app is a scam. It is that a lawful product makes choices that shift costs onto people who have little say.

---

## 3.7 Summary of Findings

| Issue | Clauses | Verdict | Main Reason |
|---|---|---|---|
| 1. Third-party contact data | 3.12, 3.13, 1.03 | Diverges | Contacts cannot be told or object. |
| 2. Price and terms presentation | 1.06, 6.07 | Diverges | The advertised 18% does not match the lender's own daily rate or example; four tenures. |
| 3. Early location prompts (Android) | 3.12, 1.02 | Partially meets | Legitimate purpose; timing and permanent denial undermine choice. |
| 4. WhatsApp-only sign-in | 1.07; 1.06 | Diverges; partially meets | Excludes users without WhatsApp; licence can be checked only outside the app. |
| 5. Unreviewed policies | 3.10, 6.08 | Diverges | Errors survived an edit to the documents consent depends on. |

---

# 4 Where the Code Runs Out

The Code is not meant to settle every case. Its Preamble calls it "not a simple ethical algorithm" and says that standards may be in tension with each other, and that the engineer must then use judgment (ACM/IEEE-CS, 1999).

Credit Xpress presents such a tension, for three reasons.

## 4.1 The Clauses Point in Opposite Directions

Clause 1.07 asks engineers to widen access for people disadvantaged by cost or circumstance. Gig drivers and market sellers have no payslips, and the app serves them by scoring other data, such as location, SMS and contacts.

Clauses 3.12 and 3.13 forbid using people's data without their authorisation. The same design choice satisfies one clause and breaks the other.

## 4.2 The Code's Priority Rule Does Not Separate the Two Sides

The Code does rank one thing: the Preamble makes the public interest "central", and Principle 1 comes first. That does not help here, because both sides are the public. A borrower's access to credit and a contact's privacy are both public-interest claims, and the Code gives no way to say how much privacy loss is worth how much access.

## 4.3 The Code Addresses Individual Engineers, but Decisions Are Made Collectively

Developers may not decide when prompts fire or what the home screen shows, because product or growth staff may.

Clause 2.09 allows an engineer to act against an employer's interest only for a "higher ethical concern". Clause 6.12 asks them to raise concerns about "significant violations", and Clause 6.13 lets them report to authorities only "when it is clear" that raising concerns internally would not work.

None of this helps when the harm is only a risk and the choice belongs to someone else.

We therefore take one dilemma and apply two theories to it, using the evidence above.

**The dilemma:** Should Credit Xpress collect data about borrowers' contacts, beyond a named emergency contact, in order to score people who have no payslip?

---

## 4.4 Utilitarianism Applied

A utilitarian counts the consequences for everyone affected and prefers the option with the greatest net benefit (Baase, 2012, ch. 1).

The benefits of broad collection are real:
- Borrowers with no payslip may get credit they would not get from a bank.
- The lender may predict defaults better.
- Better prediction could mean lower prices.

The costs fall on several groups:
- Contacts lose privacy and could be contacted about a debt that is not theirs.
- Borrowers carry the risk of pressure on their relationships, which Akanji, Egele and Stringhini (2026) link to this data.
- Trust in licensed lenders falls if a licensed app looks like an illegal one.

The difficulty is uncertainty in both directions. We found no evidence that Credit Xpress misuses the data, and no evidence of how much contact data adds to the borrower's own data, such as financial SMS, in predicting defaults.

This is where the act and rule versions differ.

**Act utilitarianism** asks whether this lender's collection does more good than harm. If Credit Xpress never contacts anyone, the harm to contacts is small and the benefit to borrowers may win.

**Rule utilitarianism** asks which policy, if adopted by every licensed lender, would do the most good. Under a rule that lenders may collect borrowers' whole address books, some lenders will misuse them. Neither borrowers nor contacts can tell which lenders are safe, because a licence does not guarantee compliance (Akanji, Egele and Stringhini, 2026).

Rule utilitarianism is the better fit because lending apps are a market, not one firm. A borrower or contact judges the practice, not one lender's private record, and Issue 5 shows that this lender's documents do not let outsiders check its record anyway.

**Conclusion:**

Utilitarianism rejects whole-address-book collection. Removing it gives up some scoring benefit, but we have no evidence of how large that benefit is, while the cost falls on many people who get nothing in return. Scoring can draw on the borrower's own data, used with their consent.

A named emergency contact is a separate question. It does not help scoring. Its purpose is reaching a borrower who has moved, and that benefit comes at a small cost to one person. Notice to that person is not strictly required on utilitarian grounds, but it lowers the expected harm, so a utilitarian would recommend it.

---

## 4.5 Deontology Applied

A deontologist asks whether the action respects each person as an end and not merely as a means, and whether its rule could be universal (Baase, 2012, ch. 1).

Three tests apply directly to our evidence.

### 4.5.1 Humanity Formula

An address-book contact's number enters a risk score for the lender's benefit. The contact has no relationship with the lender, has not been told, and cannot refuse [Figure 9] (Credit Xpress, 2026a).

The contact is used merely as a means.

### 4.5.2 Consent

The borrower's consent is valid for the borrower's own data. They accept a risk in return for a loan, and needing money does not by itself cancel that choice. If it did, no loan term could ever be agreed.

Two limits remain. First, a borrower cannot consent on someone else's behalf. Second, consent is not freely given when data the loan does not need is made a condition of applying. The early location prompts show the same pattern on a small scale [Figures 1–4].

### 4.5.3 Universalisability

The maxim is: "A lender may treat a borrower's agreement as authorising the use of other people's data."

If this were universal, anyone could authorise the use of anyone else's data, and "authorisation" would no longer mean the data subject's own say. The maxim depends on a concept that it destroys once applied universally, which is a contradiction in conception.

**Conclusion:**

Collection of address-book data is impermissible whatever the outcomes, even if this lender never misuses it.

The emergency contact is permissible only if that person is told and can refuse. Without that, even this narrower design treats a person as a means.

---

## 4.6 Comparing the Two Theories

| Aspect | Utilitarianism | Deontology |
|---|---|---|
| Whole address book | Rejected, because the rule has predictable abuse and uncertain benefit | Rejected, because contacts are used merely as means |
| Emergency contact only | Permitted; notice recommended because it lowers expected harm | Permitted only if the contact is told and can refuse |
| What makes it wrong | The expected harm to contacts and trust | The lack of authorisation, even with no harm |
| Weak point on our evidence | Depends on estimating harm and benefit we did not measure | Says little about how much of the borrower's own data may be used |

The theories agree about the whole address book and differ about why, and the difference is informative.

The utilitarian case depends on evidence we do not have: how often contact data is misused and how much it improves scoring. A careful lender could reply that its own record is clean.

The deontological case does not depend on that evidence, so it does not weaken if Credit Xpress never harasses anyone. It rests on the contacts' lack of any say, which our evidence does show.

They differ on the emergency contact. For the utilitarian, notice is a way to reduce harm. For the deontologist, it is a condition without which the design is wrong.

This is where the SE Code was silent: Clause 1.07 favours access, and Clauses 3.12 and 3.13 require authorisation. Deontology settles the part of the conflict that involves third parties, because no amount of access for one person authorises the use of another's data.

We find the combination most persuasive.

A deontological floor says that no data is taken from a person who has not been told and cannot refuse. Above that floor, utilitarian reasoning decides how much of a borrower's own data may be used and how early it may be asked for. Section 6 turns this into recommendations.
