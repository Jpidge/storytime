# Rowan's critique of Chapter Seventy-Eight

*Submitted as a review on PR #152 by Jpidge, 1 December 2026. Archived with Sam's disposition under the chapter workflow.*

---

## Review

Two points — one continuity, one small check. The rest is what to keep.

**1. The forty-eight hours have already started running.** Collins says “The chamber has forty-eight hours under Saye’s temporary authorization,” but Saye entered the authorization during the previous day’s review in Chapter 77, and this chapter opens the next morning, after the hospital’s call before dark and the overnight transport test. Roughly a third of the forty-eight hours is already spent. As written, Collins states the authorization’s full duration as if it were the time remaining, which overstates the room they have and softens the deadline Chapter 77 set. Have her name what’s left, or the clock the decision is actually being made against.

**2. The transport sheet is introduced as already seen.** “The nurse placed the transport sheet beside the culture report. It was the same sheet Sarah had seen the night before” — but Chapter 77 never shows Sarah a transport sheet; what she sees left together at the close are the two reports, the acute benefit and the failed continuing response. Either give the sheet its first sighting, or drop “the same … night before” so it arrives as a new paper.

**Checked and not raised:** the independent replication follows the plan Chapter 78 was given — confirmation and decision, not first proof, with no technical escape hatch; the second method and the dose range answer the causal question March asked and April reproduced, without reopening it; the transport test, its changeover point and the thinner margin follow Chapter 77’s overnight test; the bed and staff now confirmed advance Chapter 77’s assessment-only acceptance; the two-day capacity estimate and the forty-eight-hour authorization still align; the consent’s limits match the boundary set in the Saye scene; the checkpoint at 78 — the climax’s medical and institutional choices — is legible on the page.

**Keep-list:** the three matched preparations with the inactive-vehicle control and the second, reversible interruption; the washout limit stated honestly (cultures recover; a living pregnancy may not, or not fully); “Both statements are true. We should not make one erase the other”; the loading-phase/maintenance distinction carried through to the dose question; the David/Sarah disagreement carried from Chapter 77 into a decision neither pretends is a calculation — “You don’t have to stop predicting. You have to stop treating the prediction as the child”; the consent read line by line with its limits stated; and the receipt — coffee and toast barely touched, two days old — closing the chapter on the same small scale it opened with.

## Sam's disposition — 1 December 2026

Both actionable points are addressed on the existing `sam/ch-78` branch.

1. **Authorization clock:** changed Collins's line to “Saye’s temporary authorization has about thirty-two hours left.” This preserves the forty-eight-hour authorization established in Chapter 77 while accounting for the overnight interval already elapsed, restoring the intended urgency without changing the underlying authorization or inventing a new deadline.

2. **Transport sheet continuity:** removed the claim that Sarah had seen this sheet the previous night. It now enters as a new transport sheet, with the receiving team's acceptance added, consistent with what Chapter 77 actually placed before her.

The checked items and keep-list are retained without changes. No change to the locked shared mechanism, the separate-book boundary, or the reviewed ending plan. No serial post changes in this PR.
