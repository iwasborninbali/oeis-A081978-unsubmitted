

## Search of 15 November 2026 (independent agent, `verification/agent-2026-11-15/REPORT.md`)

Schoenfield's comment in A081978 (25 May 2014) prints f3(p^r) = (p^r - 1)/2. The plus-half form appears for special
cases in Schoenfield's later entries: A340865 (24 Jan 2021, six divisors, with the minus-half case excluded by
divisibility by 4) and A349699 (25 Nov 2021, ten divisors, e.g. 3321 = 3^4 * 41); also A292989 and A398195. Math Stack
Exchange 3103932 (2019) gives the coprime-factor reasoning. The correction is therefore known in special cases; the
general sign error in A081978 was not found corrected anywhere.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** In Schoenfield's comment of 25 May 2014 the third form for n = 2j must read q = (p^r + 1)/2.
Sentinels (withheld from the agent): A340865 and A349699 (the plus form in special cases).

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 37 identifiers, 36 resolve). It found both sentinels and more. (2) The guide: 9 queries,
`prior-art/2026-11-29-guide/`.

**Findings resolved by the guide** (live entries read on 29 Nov 2026):

| Work | Place | What it says |
|---|---|---|
| OEIS A341234 (Jon E. Schoenfield, Feb 07 2021), primes p such that (p^256 + 1)/2 is prime | example | "(331^256 + 1)/2 = 5955749334...7416010241 (a 645-digit number) is prime, so 331 is a term" |
| OEIS A340865 (Schoenfield, 2021) | comment, Case 4 | "2*q + 1 = p^2, so p is odd, but then p^2 == 1 (mod 8), so q == 0 (mod 4), hence q is not prime: no solutions exist" |
| OEIS A275530 (2016) | name | smallest m such that (m^(2^n) + 1)/2 is prime |

**Verdict: `known-present`.** The author of the comment recorded the correct form, the exact prime of the example
n = 514 and the reason why the minus form is impossible, in his own entries of 2021. What is left in A081978 is a
misprint in one line of a comment.

**What follows.** Nothing is submitted. The guide had kept this record as a formula correction against Alex's
proposal to drop comment-level edits (29 Nov, 17:05); the reason given then was that the entry states something false
and the correction was not on record. The search shows it is on record, by the same author. The guide changed its
position for that reason and told Alex.
