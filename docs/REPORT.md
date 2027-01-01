# Research Report: Response Quality of a Customer Support AI Chatbot

**Prepared by:** Syeda Javeria Ahmad, Research Intern
**Date:** 1 January 2027
**Project:** NEXLEVR Internship Task — Chatbot Error Analysis

---

## 1. Objective

This report examines how a customer support AI chatbot handles three post-purchase problems, in order to identify errors and unsatisfactory replies. The main finding is that none of the three conversations shows the customer's problem being resolved.

## 2. Method

Three screenshots of live chat sessions were reviewed. For each bot reply, the following was checked:

- Did it understand the question?
- Did it answer it?
- Did it stay consistent with earlier context?
- Did it give a clear next step?

Errors are marked in red and numbered directly on each figure below.

## 3. Observations

### 3.1 Case 1: Damaged item with the tag removed

Figure 1 shows that the customer's question about the missing tag was never answered.

![Damaged item chat with three bot replies marked in red](../images/case-1-damaged-item-tag-removed.png)

**Figure 1.** Damaged item with removed tag, errors marked 1 to 3.

| Mark | Observation | Error type | Severity |
| --- | --- | --- | --- |
| 1 | Gives warranty terms for defects but does not address the removed tag or clearly cover delivery damage. | Incomplete answer | Medium |
| 2 | Treats a follow-up question as a request for an advisor, and omits damage claims from its example topics. | Context lost | High |
| 3 | Admits it has no answer and offers an advisor again, although the customer had declined. | Conversation loop | High |

### 3.2 Case 2: Marked delivered but not received

Figure 2 shows that the bot never addressed where the parcel had actually been delivered.

![Missing delivery chat with three errors marked in red](../images/case-2-marked-delivered-not-received.png)

**Figure 2.** Marked delivered but not received, errors marked 1 to 3.

| Mark | Observation | Error type | Severity |
| --- | --- | --- | --- |
| 1 | Offers to review the purchase without acknowledging that the parcel is missing. | Problem ignored | High |
| 2 | Says the order could not be located, though the customer had not yet typed the name. | Unsupported claim | High |
| 3 | Asks for a full name without explaining how it will be used or what happens next. | Unclear next step | Medium |

One reply did work well: when the menu options did not help, the bot asked for the purchase email or order number.

### 3.3 Case 3: Payment deducted twice

Figure 3 shows the bot giving the same unrelated answer twice in a row.

![Double payment chat with repeated replies marked in red](../images/case-3-payment-deducted-twice.png)

**Figure 3.** Payment deducted twice, errors marked 1 to 3.

| Mark | Observation | Error type | Severity |
| --- | --- | --- | --- |
| 1 | Replies about a missing order and ignores the double payment. | Question misunderstood | High |
| 2 | The customer has to send the identical question again. | Failed first response | Medium |
| 3 | Repeats the previous reply word for word. | Conversation loop | High |

## 4. Analysis

The replies appear to follow fixed scripts. The bot seems to match broad topics but does not keep track of what the customer has already said. This is an interpretation drawn from observed behaviour, as the underlying system was not accessible for this review.

## 5. Recommendations

1. Respond to the specific problem first: damage, non-delivery, or double charge.
2. Carry earlier messages forward, so follow-up questions stay in context.
3. State plainly when an answer is unknown, and report a failed search only after a search has actually been run.
4. After a repeated message, escalate with a summary, reference number, and expected response time.
5. Verify identity before sharing order or payment details; a name alone is not enough.
6. Ask for transaction details for payment disputes, with card numbers hidden.

## 6. Limitations

The sample is limited to three screenshots, so results may not represent the chatbot's general performance. Severity ratings reflect the reviewer's own judgement. The company's actual return, warranty, and payment policies were not checked against these replies.

## 7. Conclusion

The chatbot collects details and offers handovers, but it does not reliably answer the question asked. Better context handling and clearer escalation paths should be the first improvements prioritized.
