# 5 Critical Reflection

## 5.1 What Applying the SE Code Taught Us

Before applying the SE Code, we expected to use it as a checklist for whether the software met an ethical standard. Applying it to the collection of contact information showed instead that its responsibilities can compete. Collecting contacts may widen access to credit for borrowers without payslips (Clause 1.07). It also takes data from people who neither agreed to the collection nor know about it (Clauses 3.12 and 3.13). As Section 4.2 shows, the Code's one priority rule, the public interest, does not separate the two sides, because both are members of the public.

The other issues taught us something different. Issues 2 and 5 were not dilemmas. The Code's clauses on accuracy (6.07) and review (3.10, 6.08) gave a clear answer, and the hard part was establishing the facts from outside. Our own arithmetic on the lender's example (Section 3.2) did more than any clause to show that the "18%" label was misleading. We learned that the Code is most useful when the facts are settled, and least useful when, as in Issue 1, the facts are settled but the values conflict.

So professional engineers cannot rely on the Code alone. They must use their own judgement to find a design that respects the rights of contacts while still helping borrowers. They must ask whether the risk to indirect stakeholders, such as contacts, is justified by the benefit to direct stakeholders, such as borrowers, and whether the same benefit can be achieved with less risk. Being legally acceptable is not enough. Reading contacts already breaks Google's policy (Google, 2026), and it may conflict with the consent and notice principles of Malaysia's Personal Data Protection Act 2010 (ss. 6–7). The company itself also claims PDPA protection. 

## 5.2 Limits of Our Method

Our evidence comes from outside the app: screenshots, public documents, store listings and store reviews. Our Part 2 plan had three steps. We coded store reviews (217 on Google Play and the 10 shown on the App Store) and retested on iOS, which showed that the early prompts are not limited to Android [Figures 10, 11]. We did not sign up to record the Moneylending Agreement, because doing so would have given the app the contacts, SMS and location access this report questions. As a result, Issue 2 rests on the lender's public example and not on a real agreement, and we have no direct evidence about how collected contacts are used. The reviews fill part of that gap, but they are self-selected, unverified and not a random sample. As we could not contact the company, the app's design choices are judged from statements published online. Some of these were captured later than our October to November evidence, so they may differ from what users saw earlier. Our verdicts are therefore about design and documentation, not about proven harm, and we have tried to word them that way.

Deciding not to sign up was itself an ethical choice, and it taught us something. We would not hand over our own contacts to test the app, yet the app asks every applicant to do exactly that. Applicants in financial need are less able to make the choice we made.

## 5.3 Ethical Theory Comparison

Applying utilitarianism widened our view. A decision that benefits one group, the borrowers, can risk the privacy and safety of another, the contacts. Utilitarianism counts both groups. Applied as a rule across all lenders (Section 4.4), it rejects collecting whole address books, because some lenders will misuse the data and outsiders cannot tell which ones. Its weakness is that this conclusion depends on how harm and benefit are estimated. A lender that argued its own record was clean, and that contact data greatly improved scoring, could reach a different result under act utilitarianism.

Deontology reinforced that consent is not just a way to prevent bad outcomes. It is a duty to respect each person's autonomy. Unlike utilitarianism, deontology judges an action by whether it respects people's rights, whether or not it benefits anyone. Its weakness is that it says little about how much of the borrower's own data is reasonable to use once consent is given.

The two theories complement each other. Utilitarianism evaluates consequences, and deontology sets boundaries that should not be crossed. Relying on either alone has limits. Utilitarianism alone leaves contacts' privacy at the mercy of an estimate we could not make. Deontology alone sets the boundary but does not tell engineers how to keep the benefits of alternative lending within it.

## 5.4 Reconciling Conflicting Perspectives

Ethical decision-making therefore needs to consider both the consequences of decisions and the rights of the people affected. Engineers must find other ways to widen access to credit without taking away third parties' control over their own information.

The contacts' right to be told and to refuse must come first. Two separate functions need to be kept apart. For **scoring**, the lender should rely on the borrower's own data, used with the borrower's consent, such as payment receipts or financial SMS, and not on contacts. For **reaching a borrower who has moved**, the lender can ask for one named emergency contact instead of the whole address book. It should tell that person and let them refuse. Collecting only what each purpose needs keeps the benefit of the service and removes the risk of pressure from debt collectors on people who never borrowed.

## 5.5 Professional Responsibilities

During design and implementation, engineers should consider whether a design could harm any stakeholder. Following instructions or meeting legal requirements does not by itself fulfil their professional responsibilities, and they should judge independently whether business objectives conflict with ethical principles.

Section 4.3 showed that many of these decisions belong to product or growth staff, not to the engineer. That does not leave the engineer without duties. Clause 3.10 still makes them responsible for reviewing the documents they work on. Clause 6.12 asks them to raise concerns with the people involved. Clause 2.09 allows them to act against the employer's interest when a higher ethical concern is at stake. Raising a concern is within an engineer's power even when the decision is not.

Indirect stakeholders should also be considered, even though they never use the software, because the decisions of direct stakeholders affect them. In this case, contacts risk unwanted contact and debt-collection pressure despite having no part in the loan agreement.

Finally, engineers should keep monitoring a system after release. Clause 6.08 asks them to take responsibility for "detecting, correcting, and reporting errors" in software and documents. Credit Xpress shows why. Its privacy policy was edited after release without fixing its known errors or updating its effective date (Section 3.5). Monitoring should check whether data practices collect more than is needed, and engineers should correct problems instead of merely documenting them.

Credit Xpress also shows that a company's public statements need checking against its own documents. This contradiction can be seen between what its website promises and what its policy says. Its website promises that users can "request data export or deletion any time via support" and that their data is "used only for loan processing & regulatory compliance, never sold for marketing" (Credit Xpress, 2026c). However, its privacy policy doesn't mention any deletion right except for children's data, and it lists promotional materials and research as purposes (Credit Xpress, 2026a) which contradicts "used only for loan processing". A routine comparison of these texts before release would have caught the difference. Engineers should treat this as part of their duty under Clause 6.08 to detect and correct errors in documents, not leave it to legal or marketing departments.
