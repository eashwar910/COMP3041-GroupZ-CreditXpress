# 4. Where the Code Runs Out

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

The difficulty is uncertainty in both directions. Store reviews allege aggressive collection calls to borrowers, but we found no evidence that Credit Xpress uses contact data in them, and no evidence of how much contact data adds to the borrower's own data, such as financial SMS, in predicting defaults.

This is where the act and rule versions differ.

**Act utilitarianism** asks whether this lender's collection does more good than harm. If Credit Xpress never contacts anyone, the harm to contacts is small and the benefit to borrowers may win.

**Rule utilitarianism** asks which policy, if adopted by every licensed lender, would do the most good. Under a rule that lenders may collect borrowers' whole address books, the practice creates opportunities for misuse and exposes contacts to risks they cannot assess or control. Neither borrowers nor contacts can reliably distinguish lenders that handle this information responsibly, because a licence does not guarantee compliance (Akanji, Egele and Stringhini, 2026).

Rule utilitarianism is the better fit because lending apps are a market, not one firm. A borrower or contact judges the practice, not one lender's private record, and Issue 5 shows that this lender's documents do not let outsiders check its record anyway.

**Conclusion**

Utilitarianism rejects whole-address-book collection. Removing it gives up some scoring benefit, but we have no evidence of how large that benefit is, while the cost falls on many people who get nothing in return. Scoring can draw on the borrower's own data, used with their consent.

A named emergency contact is a separate question. It does not help scoring. Its purpose is reaching a borrower who has moved, and that benefit comes at a small cost to one person. Notice to that person is not strictly required on utilitarian grounds, but it lowers the expected harm, so a utilitarian would recommend it.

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

**Conclusion**

Collection of address-book data is impermissible whatever the outcomes, even if this lender never misuses it.

The emergency contact is permissible only if that person is told and can refuse. Without that, even this narrower design treats a person as a means.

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
