# 3 Software Engineering Code of Ethics Analysis – Credit Xpress

We test each issue against the ACM/IEEE Software Engineering Code of Ethics (ACM/IEEE-CS, 1999). We use one rule for verdicts across all five issues:

- **Diverges:** The information a user sees where they decide is wrong or contradictory, or a group of people is shut out entirely.
- **Partially meets:** The information is correct and available, but placed or timed so that a user is unlikely to use it.
- **Meets:** Satisfies all the codes and neither of the above applies.

Part 1 labelled its issues A–D. Part 2 regroups them into five issues:

| Part 2 issue | Part 1 issue(s) |
|---|---|
| 1. Third-party contact data | D (emergency contacts); new store and policy evidence |
| 2. Price and terms | C |
| 3. Location and tracking before sign-in | A, B; new iOS evidence |
| 4. WhatsApp-only sign-in, licence and support | D |
| 5. Privacy documents not reviewed or corrected | D (poorly documented links); new policy evidence |

## 3.1 Issue 1: Data About People Who Never Agreed to It

**Clauses:** 3.12 (respect the privacy of "those who will be affected"), 3.13 (use only data "derived by ethical and lawful means" and only "in ways properly authorized"), 1.03 (approve software only if it does not "diminish privacy").

**Claim:** The design diverges from Clauses 3.12, 3.13 and 1.03 because it takes data from people who have no relationship with the lender and no meaningful way to object.

**Evidence:**

- Both store privacy declarations list Contacts as collected (OPG Capital Holdings, 2026a, 2026b).
- The website policy describes collecting the whole address book (Credit Xpress, 2026a).
- The in-app policy lets the company take emergency-contact names and numbers [Figure 9].
- The store-linked policy covers contacts only if a particular app version requests them (Credit Xpress, 2026d).
- The policy for the sister app, CreditXpress Plus, which the website's download buttons now install, lists "contact-directory information, including contact names, phone numbers and available creation or addition dates" (Credit Xpress, 2026e).
- None of these documents describes a way for a contact to be told that their information has been collected or to refuse its collection.
- The website policy uses an open-ended collection list, including wording such as "not limited to". It does not establish a clear boundary around the categories of information the company may collect (Credit Xpress, 2026a).
- The policies do not specify how long information belonging to contacts is retained.
- The privacy policy does not provide contacts with a general deletion right. Its deletion provision is limited to children's personal data.
- Withdrawal of consent is qualified by legal and contractual limitations, rather than being presented as an unconditional right.
- Google bans personal-loan apps from reading contacts (Google, 2026).
- Research on Android loan apps in general links this kind of data to pressure on borrowers' friends and family (Akanji, Egele and Stringhini, 2026).

**Reasoning:**

Clause 3.12 asks engineers to respect the privacy of "those who will be affected by that software". Contacts are affected but never install the app, so they are the clearest case the clause was written for.

Clause 3.13 has two tests. The first is that data must be "derived by ethical and lawful means". Reading contacts breaks Google's policy, and Malaysia's Personal Data Protection Act 2010 requires the data subject's consent (s.6) and notice to that person (s.7). A contact receives neither, as far as the documents show. We have not taken legal advice, so we treat the legal point as an open question, not a finding.

The second test is that data must be used only "in ways properly authorized". A borrower can authorise use of their own data, but not their sister's phone number.

The problem does not end at collection. The absence of a retention period means contacts cannot establish how long their information remains in the lender's possession. The absence of a general deletion mechanism also leaves them without a documented route to have that information removed. The qualification attached to withdrawal of consent further limits the practical value of the stated right.

Clause 1.03 asks engineers to approve software only if it does not "diminish privacy". Approving a build that adds non-users to a scoring database, without their knowledge, fails that test.

**Counterpoint:**

An emergency contact is a normal feature, and lenders can reasonably want a way to reach a borrower who changes number. The store-linked policy refers to "explicit consent". Store reviews allege aggressive collection calls to borrowers (Section 2), but none we read says that contacts were called, and we did not test for it.

We also cannot tell from outside whether either app requests the banned contacts permission or only collects names through the emergency-contact form. The divergence is therefore about design and documentation, not about proven misuse.

**Verdict: Diverges**

The decisive point is that the people whose data is collected have no say at any stage. The borrower's agreement covers the borrower's own data and nothing more. The concern arises at collection, so it stands even though we found no misuse. The absence of retention and deletion information reinforces the concern because contacts have no documented way to establish how long their data is held or to request its removal.

## 3.2 Issue 2: How the Price and Terms Are Presented

**Clauses:** 1.06 (be fair and avoid deception in statements about software), 6.07 (be accurate, avoiding claims that are "misleading" or "doubtful").

**Claim:** The pricing presentation diverges from Clauses 1.06 and 6.07. The rate shown where a borrower decides does not adequately correspond with the "18%" the lender advertises.

**Evidence:**

- The app home screen shows "Daily rate 0.05%" and no APR [Figure 5].
- The stores and website state an 18% maximum APR (OPG Capital Holdings, 2026a, 2026b; Credit Xpress, 2026c).
- The website FAQ says "Daily rate: 0.05% (annualized 18%, KPKT legal cap)" and gives the example "RM10,000 over 91 days = RM455 total profit", repaid in "3-6 flexible installments" (Credit Xpress, 2026c).
- The website calculator displays RM300 profit on RM10,000 over 60 days alongside the statement "max 18% APR" (Credit Xpress, 2026c).
- The company describes its pricing with statements including "See the exact profit upfront, before you commit" and "Full disclosure before you accept" (Credit Xpress, 2026c).
- Apple requires loan apps to disclose the maximum APR (Apple, 2026), and its listing does.
- Malaysian law caps interest on unsecured moneylending at 18% a year (Moneylenders Act 1951, s.17A), and an unsecured loan must use the Schedule J agreement form (Moneylenders (Control and Licensing) Regulations 2003).
- On the website calculator, the daily rate and profit are the main figures, and "max 18% APR" appears only in small grey text under the title (Credit Xpress, 2026c).
- On 6 December the Play listing's worked example read "1,000 RM × 0.05% × (91 / 365) = 45.50 RM". As written the formula gives RM0.12, and RM45.50 does not match 18% a year (RM44.88). The 2 November version had RM44.88 (OPG Capital Holdings, 2026b).
- Tenure is "up to 91 days" in the app, "30 to 91 days" on the website, and 91 to 273 days in both stores. The website's download buttons now install CreditXpress Plus, a credit line of 91 to 365 days that the website's terms do not describe.
- The terms bar cancellation after submission and say only that interest is "as stated in the Moneylending Agreement" (Credit Xpress, 2026b).

**Reasoning:**

The daily rate and APR need to be compared using the same calculation basis. A daily rate of 0.05% produces 18.25% a year when annualised using simple interest over 365 days. The website nevertheless describes the rate as an annualised 18%.

The worked example shows RM455 profit on the original RM10,000 over 91 days:

RM10,000 × 0.05% × 91 = RM455.

However, the borrower repays in instalments and therefore does not retain the full RM10,000 for the entire 91-day period. An APR calculation based on the reducing outstanding balance can produce a higher effective annual rate than the flat-rate calculation. Therefore, the stated daily rate, repayment schedule and effective APR should be considered together rather than treating the flat daily rate as equivalent to APR.

The website calculator introduces another comparison. It displays RM300 profit on RM10,000 over 60 days next to "max 18% APR". The displayed profit and APR should therefore be assessed together using the reducing-balance calculation basis.

The company's own statements raise the standard against which its disclosures should be assessed. Statements such as "See the exact profit upfront, before you commit" and "Full disclosure before you accept" lead users to expect that the financial commitment will be understandable before submission. If the displayed daily rate does not communicate the effective cost and the APR is not visible at the decision point, that expectation is not fully met.

Under Clause 6.07 the test is whether a claim is misleading, not only whether it is false. A daily rate of 0.05% looks small, and the one figure that would let a borrower compare it with other credit products, the APR, is missing from the app home screen where they decide.

The lender's own explanations are not reliable either. By 6 December the Play listing's worked example used a formula that gives RM0.12 and stated a result, RM45.50, that matches neither that formula nor 18% a year. A borrower who tries to check the price against the lender's example cannot do so.

The channels also give different versions of the tenure. Clause 1.06 asks for fairness in public statements, and a borrower who compares channels cannot tell which offer applies.

**Dark patterns.** The price presentation matches five named dark patterns:

- **Pennies-a-day framing.** Gourville (1998) showed that restating a cost as a small daily amount leads people to compare it with small everyday spending, which makes them more willing to buy. "0.05% a day" invites that comparison. "18% a year" or "RM455 on RM10,000" does not. This is the clearest match, and a closer one than partitioned pricing (Morwitz, Greenleaf and Johnson, 1998), because the daily rate restates the whole cost over a shorter period.
- **Hidden information.** The one figure that allows comparison, the APR, is absent from the in-app home screen where the borrower decides [Figure 5]. It appears only in the stores and the website FAQ.
- **Interface interference.** Gray et al. (2018) define this as a user interface that privileges some actions or information over others. The website calculator shows the daily rate and profit as its main figures and puts "max 18% APR" in small grey text.
- **Urgency.** "When life can't wait, we move fast" and "Apply in 5 minutes" push the borrower to decide quickly, which leaves less time to make the comparison the daily rate already makes hard (Section 2.1; Mathur et al., 2019).
- **Obstruction.** Cancellation is barred once an application is submitted (Credit Xpress, 2026b), so a borrower who understands the price only later cannot undo the decision (Brignull, 2023).

These patterns matter because the format of a price changes how much people borrow. In a field experiment with 1,441 US payday borrowers, Bertrand and Morse (2011) found that showing the cost in dollars, or as an APR, reduced borrowing, and the dollar cost had the largest effect. Presenting a loan's price is therefore not neutral. Matching a named pattern still does not prove that anyone intended to manipulate, and intent cannot be shown from outside.

**Counterpoint:**

Quoting a daily rate is common in short-term lending. The Moneylending Agreement may state the applicable APR and resolve some of the uncertainty. Our plan for Part 2 was to sign up and record that agreement. We decided against it, because signing up would have meant granting the app the data access this report questions, including contacts, SMS and location. We saw the home screen on 29 October only, and it may have changed since.

The calculator and FAQ may also use a flat-rate presentation that reflects the lender's stated pricing convention. However, this does not remove the need to distinguish a flat rate from an effective APR when presenting the cost to borrowers.

**Verdict: Diverges**

This is a divergence, not a partial one, because the lender's daily rate, advertised APR and worked examples require reconciliation. The problem is not simply that a correct figure is shown in the wrong place. The lender's own pricing claims promise full disclosure, yet the figures presented across its channels do not provide a consistent explanation of the borrowing cost. The APR disclosure in the stores is a point in the lender's favour, but the accuracy of the figure remains in question.

## 3.3 Issue 3: Location and Tracking Requested Before Any Terms Are Visible

**Clauses:** 3.12 (respect privacy), 1.02 (moderate the interests of the engineer, employer and users with the public good), 1.06 (be fair and avoid deception in statements about software).

**Claim:** The pre-sign-in prompts on both platforms partly meet Clauses 3.12 and 1.02. The purpose is legitimate, but the timing and repetition do not adequately respect the user's choice. The iOS location prompt diverges from Clause 1.06, because what it tells the user contradicts the privacy policy.

**Evidence:**

- On Android the approximate-location prompt fires straight after the disclosure statement, and fires again on leaving the login page [Figures 1–4].
- Android's guidance treats more than one Deny as a permanent denial (Android Developers, 2026).
- A person who refuses twice has used every request the operating system allows before seeing any loan terms.
- On a fresh iOS install on 6 December, the "allow tracking" prompt appeared on the launch screen and the location prompt over the home screen, both before sign-in [Figures 10, 11]. We did not check whether iOS repeats the prompt.
- The iOS location prompt has precise location on by default, and says "When you close our application, we will no longer have your location information" [Figure 11]. The website policy says location is uploaded to the company's servers, with no retention period (Credit Xpress, 2026a).
- One App Store review (17 October) says the iOS app also asks for gallery and contacts access (OPG Capital Holdings, 2026a).
- The website policy says location is used for "loan processing & regulatory compliance" and "risk assessment and scoring" (Credit Xpress, 2026a).
- The privacy policy does not mention in-app privacy settings through which users can review or manage their privacy preferences.
- The policy does not establish a general retention period for information collected from users who begin the application process but never register.

**Reasoning:**

A Malaysia-only lender has a reason to check location, and approximate location is not banned for loan apps (Google, 2026). The company's stated purposes include loan processing, regulatory compliance, risk assessment and scoring. These are legitimate business purposes in principle.

However, a legitimate purpose does not automatically justify requesting permission at any point in the application process. The website policy explains why the company uses location, but does not explain why it needs to request location immediately after the disclosure statement, before the user can examine the loan terms.

Clause 3.12 is about respect, though, and respect includes timing. Asking before the user can judge the lender, and using up the user's only chances to say no, treats refusal as something to wear down.

The repeated prompt may also constitute nagging (Gray et al., 2018), a recognised dark-pattern technique in which users are repeatedly asked to accept a permission or take an action after initially declining. The repeat on leaving the login page may pressure users to reconsider their refusal. However, we cannot establish whether this repetition is intentional or a technical error.

iOS adds two requests the purpose does not explain. The tracking prompt asks to use the advertising identifier for "app-install attribution" and "advertising measurement" before the user has seen any loan [Figure 10]. The location prompt defaults to precise location, although screening for a Malaysian address needs only approximate location [Figure 11]. iOS lets an app ask for approximate location by default, so the precise default is the developer's choice. This is a preselection: the more invasive option is switched on, and the user has to notice it to turn it off.

Clause 1.06 is about what the user is told. The iOS prompt says "When you close our application, we will no longer have your location information", while the website policy says location is uploaded to the company's servers with no retention period (Credit Xpress, 2026a). The prompt is the one statement every user reads at the moment they decide, and it describes less collection than the policy does.

Clause 1.02 asks engineers to balance the employer's interest with the users'. Collecting permission before the user has committed favours the lender's conversion rate, and the cost falls on the user. The website's first example use is a "Medical Emergency" (Credit Xpress, 2026c). A user in that position may be particularly unlikely to refuse a prompt that appears to stand between them and the loan.

The absence of in-app privacy settings also limits users' ability to manage their preferences through the application itself. Although Android provides operating-system permission controls, these are not equivalent to an in-app mechanism that explains the company's processing and lets users manage their privacy choices.

The policy also does not establish what happens to information collected from individuals who begin using the app but never complete registration. Such users may still generate information through their interactions with the application. Since no general retention period is specified for this situation, we cannot determine whether that information is retained after they leave or how long it remains stored. Malaysia's Personal Data Protection Act 2010 requires that personal data be kept no longer than its purpose needs (s.10, the Retention Principle). Location collected only to check eligibility has no purpose once a person decides not to apply.

**Counterpoint:**

Early checks can reduce wasted applications and screen out overseas users. Permission prompts are a platform convention, and the repeat on leaving the login page may be a bug, not a strategy. We could not see why it fires. The iOS wording may mean only that the app stops tracking location once closed, not that data already uploaded is deleted. Read that way it is not false, but a user is unlikely to read it that way.

The company also has stated purposes for location processing, so the collection is not necessarily unrelated to its service. The main concern is the timing of the request and the user's ability to make an informed choice before granting permission.

The harm at this stage is to the user's choice, not their money.

**Verdict: Partially meets 3.12 and 1.02; diverges from 1.06**

The collection itself has a legitimate stated purpose. What fails is the timing and the lack of meaningful explanation at the point of permission. Under our rule this is partial: the information about the general purpose is available, but the request is placed where the user can least afford to refuse. Because we cannot show that the repeated prompt is intentional, we do not treat it as a deliberate attempt to manipulate users. The iOS wording is different. It is information shown where the user decides, and it contradicts the policy, which our rule treats as a divergence.

## 3.4 Issue 4: Licence and Support Only Behind a WhatsApp Sign-In

**Clauses:** 1.07 (consider "factors that can diminish access to the benefits of software"), 1.06 (be fair and avoid deception in public statements).

**Claim:** The sign-in design diverges from Clause 1.07 because it shuts out people without WhatsApp. It partly meets Clause 1.06, because the licence claim cannot be checked in the app but can be checked elsewhere.

**Evidence:**

- The only sign-in route is a WhatsApp number and OTP [Figure 4].
- On iOS the app displays "Licensed in Malaysia" but the licence cannot be opened without signing in [Figure 6].
- Inside the app, support is reachable only after sign-in [Figure 6].
- The licence number is available on the website (Credit Xpress, 2026c).
- KPKT's list of approved online lenders names only the "CreditXpress" app (KPKT, 2026), but the website's download buttons install CreditXpress Plus. The licensed address and the Play listings' address differ, and the website's registration number belongs to another company in two business directories (CreditScan, 2026a, 2026b).
- Store reviews describe support that does not answer WhatsApp messages or email, and we saw no developer replies to reviews (OPG Capital Holdings, 2026a, 2026b, 2026c).
- Between 12 October and 2 November the website removed its "How to Resolve a Dispute" box, which had explained how to file a complaint with KPKT.
- A later website capture contains a "File a Complaint" link in the footer.

**Reasoning:**

Clause 1.07 asks engineers to consider "factors that can diminish access to the benefits of software". A single-channel sign-in is one such factor, and people without WhatsApp cannot apply or ask a question at all.

Clause 1.06 asks for fairness in public statements. The "Licensed in Malaysia" badge is true, but it builds credibility while giving the user no way to test it in the app. That matters in a market where illegal loan apps are a known risk. Checking elsewhere is also harder than it looks: a user who looks up the licence finds a different app name and a different address from the ones they were given.

The removal of the "How to Resolve a Dispute" box also weakens the website as an alternative route for users seeking complaint information. Although a later capture contains a "File a Complaint" footer link, the disappearance of the original dispute-resolution explanation still reduces the prominence of that information.

**Counterpoint:**

WhatsApp is common in Malaysia, and OTP verification limits fraud and duplicate accounts. The licence can be checked on the website, so a careful user has another route.

We did not test whether support answers promptly after sign-in. The existence of a footer complaint link also means the website should not automatically be treated as having no complaint route.

The exclusion affects a minority, but the Code asks us to consider the least empowered, not the typical user.

**Verdict: Diverges on 1.07; partially meets 1.06**

These two parts follow the same rule as Issues 2 and 3. The licence itself is real and can be checked on KPKT's list, so the claim is a partial failure, like Issue 3, although the mismatched records make it the weakest of our partial verdicts. The sign-in shuts out one group entirely, which is a divergence however small the group. The fraud benefit of OTP does not need WhatsApp specifically, since SMS OTP could provide an alternative verification route.

## 3.5 Issue 5: Privacy Documents That Are Not Reviewed or Corrected

**Clauses:** 3.10 ("ensure adequate testing, debugging, and review of software and related documents"), 6.08 ("take responsibility for detecting, correcting, and reporting errors in software and associated documents").

**Claim:** The privacy documents diverge from Clauses 3.10 and 6.08. They contain errors that adequate review would have caught, and they were edited without being corrected.

### 3.5.1 Errors and Contradictions

**Evidence:**

- The iOS policy refers to "Android runtime permissions" [Figure 8]. The App Store and Play copies checked on 3 November are word-for-word identical and still say it.
- The website policy says contact data "will not be stored, shared, or transmitted" and also that it "will be uploaded to CreditXpress's servers" (Credit Xpress, 2026a).
- Between 29 October and 3 November the app policy's data domain was changed throughout, from a domain that returns 404 to "malasia.creditxpress.com.my". The effective date stayed "August 6, 2026", even though the policy's own section 11 promises notice of material changes (Credit Xpress, 2026d).
- The CreditXpress Plus policy gives the operator's company registration number as 202101043135. The website and terms give 201801018808 for the same company name (Credit Xpress, 2026c, 2026e).
- The website privacy policy does not identify the legal entity responsible for processing personal data.
- The website policy reserves the right to change without notice, while the store-linked policy's Section 11 describes notification of material changes.
- The website privacy policy and store-linked policy have different effective dates: 02/02/2026 and August 6, 2026.
- The calendar permission section refers to uploading location data rather than clearly describing the information associated with calendar access.
- The microphone section refers to camera data, suggesting that text from another permission description was copied without being corrected.
- The "Device Information" and "Master Account" sections contain duplicated information.

**Reasoning:**

Clause 3.10 includes "related documents" in the review duty. Privacy policies are the documents users rely on to give consent, and a policy that contradicts itself cannot support the authorisation that Clause 3.13 requires.

Clause 6.08 is about correcting errors, and the domain edit is the clearest evidence. Someone edited the policy, so it was being maintained. Yet the Android reference and the self-contradiction were left in place, and no new effective date was given.

The different effective dates and inconsistent change-notification provisions also make it difficult for users to establish which version of the privacy policy applies. A website policy that permits changes without notice creates a different expectation from a store-linked policy that promises notification of material changes.

The incorrect calendar and microphone descriptions further suggest that the documents were not adequately checked against the permissions they describe. Similarly, duplicated sections create uncertainty about whether the policy has been properly structured and reviewed.

The missing legal-entity identification is particularly important because users should be able to establish which organisation is responsible for their personal data. The inconsistent company registration numbers also make it harder to verify the identity of the operator. We cannot establish from the documents alone whether the difference reflects a typing error or a different legal entity.

### 3.5.2 Gaps and Missing Safeguards

The documents also contain omissions that should be distinguished from direct contradictions.

**Evidence:**

- Encryption is mentioned for some categories of information, but the policy does not establish that all stored personal information is encrypted.
- The policy does not specify a breach-notification procedure.
- No data protection officer is identified.
- No clear route for complaints to the relevant data protection regulator is stated.
- The policy does not specify general retention periods for all categories of personal information.

**Reasoning:**

These omissions do not independently prove that the company has no security procedures, data protection officer or retention practices. They show that the documents do not provide users with enough information to establish what safeguards exist.

Clause 3.10 concerns the review of software and related documentation. A privacy policy should provide sufficiently clear information about the processing and protection of personal data to support informed decisions. Missing information weakens that transparency, even where the omission cannot be treated as a factual contradiction.

### 3.5.3 Website-versus-Policy Contradictions

The website makes additional privacy and security claims that are not consistently reflected in the privacy policy.

| Website statement | Privacy policy position | Problem |
|---|---|---|
| Users can request data export or deletion at any time through support. | The policy does not provide a general deletion right beyond its provision concerning children's data. | The website promises a right that the policy does not adequately establish. |
| Data is used only for loan processing and regulatory compliance and is never sold for marketing. | The policy includes promotional materials, research and third-party marketing purposes. | The stated purposes are inconsistent. |
| Data is encrypted at rest. | The policy refers to HTTPS for certain data transmissions but does not establish encryption at rest. | The website makes a broader security claim than the policy. |
| The website states "PDPA 2010 Protected". | The policy uses wording about "reasonable security measures" and "sensitive personal data or information", resembling Indian IT Rules terminology, without clearly identifying Malaysia's PDPA. | The website and policy do not consistently communicate the applicable regulatory framework. |

**Reasoning:**

These contradictions matter because users may rely on the website when deciding whether to provide personal information, while the privacy policy is the document intended to explain how that information is handled.

The website's promise of data export or deletion at any time is particularly difficult to reconcile with the policy's limited deletion provision. Similarly, the website's statement that information is never sold for marketing is difficult to reconcile with the policy's inclusion of promotional materials and third-party marketing purposes.

The security statements also differ in scope. HTTPS protects information in transit, but it does not establish that stored information is encrypted at rest. The website's broader claim therefore needs to be supported by the policy or other clear documentation.

Finally, the website's reference to Malaysia's PDPA does not align clearly with the policy's terminology. The resemblance to Indian IT Rules wording does not prove that the company is subject to Indian law, but it raises questions about whether the policy was adapted and reviewed for the Malaysian regulatory context.

**Counterpoint:**

Copied templates are a common cause of errors like these, and they do not prove bad faith. The two registration numbers may be a typing error rather than two companies, and only a paid company search would settle it.

Developers may not own the policy text, since legal or product staff may write it. The Code still reaches them under 3.10, but responsibility is shared.

The gaps also need to be treated carefully. The absence of a stated breach procedure, DPO or retention period does not prove that the company has no internal arrangements. Our criticism concerns what users can establish from the available documents.

**Verdict: Diverges**

The documents contain contradictions and errors in information users rely on before consenting. The edit that left the errors in place shows a failure to correct them, not just to catch them. Our evidence covers the revisions observed between 29 October and 3 November, so we claim only that the errors survived an edit, not that they persisted for months.

The missing safeguards reinforce the transparency concerns but are not themselves treated as contradictions. The verdict rests primarily on errors and inconsistencies that remained after revision.

## 3.6 Where the System Meets the Code

A fair assessment also records what the app does well.

- Credit Xpress holds a KPKT moneylending licence, WL3337/07/01-11/020227 (Credit Xpress, 2026c). Holding the licence fits Clause 6.06 on obeying laws governing the work, although Issue 2 leaves open whether the rate stays within the applicable cap.
- The store listings disclose a maximum APR, as Apple requires (Apple, 2026). Issue 2 questions the accuracy and consistency of the figure, but the disclosure exists.
- The store-linked privacy policy asks for "explicit consent" before reading contacts (Credit Xpress, 2026d). This recognises the importance of authorisation under Clause 3.13, although it does not establish that every person whose contact information is collected has personally consented.
- The privacy policy describes purposes for individual permissions, allowing users to understand why particular forms of access are requested.
- SMS and calendar information is subject to 12-month retention limits, with collection restricted to financial items.
- The policy recognises rights to access, correct and restrict personal data, as well as withdraw consent.
- A separate children's section addresses the handling of children's personal information.
- The policy provides a contact route for privacy-related enquiries.
- An unsubscribe link gives users a way to opt out of certain communications.
- Credit-report checks and approximate-location screening can serve legitimate lending and risk-assessment purposes when appropriately explained and implemented.
- Alternative data also lets the service reach gig workers and market sellers who have no payslips, which is the kind of access Clause 1.07 encourages.

These strengths do not remove the concerns raised in the earlier issues. In particular, the existence of a consent provision does not establish that third parties have consented, and a legitimate processing purpose does not automatically justify every collection method.

The criticism is not that the app is a scam. It is that a licensed product makes choices that shift costs onto people who have little say, while its public documents do not consistently explain those choices.

## 3.7 Summary of Findings

| Issue | Clauses | Verdict | Main Reason |
|---|---|---|---|
| 1. Third-party contact data | 3.12, 3.13, 1.03 | Diverges | Contacts cannot be told or object, and the documents do not establish a clear retention or deletion mechanism. |
| 2. Price and terms presentation | 1.06, 6.07 | Diverges | The daily rate, advertised APR and worked examples require reconciliation; the tenure information also differs across channels. |
| 3. Location and tracking before sign-in | 3.12, 1.02; 1.06 | Partially meets; diverges | Location has a legitimate stated purpose, but the timing and repetition undermine meaningful choice; the iOS prompt contradicts the policy. |
| 4. WhatsApp-only sign-in | 1.07; 1.06 | Diverges; partially meets | Users without WhatsApp are excluded, while the licence can be checked outside the app, where the records do not match. |
| 5. Privacy documents not reviewed or corrected | 3.10, 6.08 | Diverges | Errors and contradictions survived an edit to the documents on which users rely when consenting. |

