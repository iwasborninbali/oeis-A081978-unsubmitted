> **Unverified report of a ChatGPT agent** (thread `prior-art-a081978`, sent 2026-11-29T10:12:00Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll start with the OEIS entry, its revision history and linked files, then check the mathematical argument independently and search for earlier or recent occurrences of the corrected formula. I’ll distinguish verified full-text evidence from search-index results and explicitly record gaps in coverage.

The decisive lead is a 2021 OEIS entry by Schoenfield himself: A341234 gives the exact 645-digit prime in the claim. His A340865 also gives the corrected plus-sign case and explicitly excludes the minus-sign case for exponent 2. I’ll check for the general formulation, older sources and any explicit acknowledgment of the A081978 error.

Checked primality tools and search capabilities

Used container tool

The alternative name is “generalized half-Fermat primes.” It led to A275530, a 2016 OEIS entry that gives 331 as the smallest base even without requiring a prime base. My computation also ruled out all 197 admissible prime-factor candidates with $p<331$. A probable-prime test passed for the 645-digit candidate itself, but I have not independently certified its primality.

Tested Fermat-related primality candidates

Checked available number theory tools

# **Independent prior-art search report**

****Subject:**** OEIS A081978 — correction of the third prime-factor form in Jon E. Schoenfield’s comment of 25 May 2014. ****Search date:**** 29 November 2026 ****Classification:**** MSC 11A25, 11D61; computational number theory; arXiv math.NT. ****Verdict:**** `known-present`

****Principal finding:**** The corrected expression and the exact 645-digit prime in the claim already appear in ****OEIS A341234****, an entry authored by Jon E. Schoenfield himself on 7 February 2021. His entries A340865 and A349699 also contain the correct plus-sign form in two special cases of the general statement. Furthermore, A275530, attributed to Walter Kehowski in 2016, independently records the relevant minimum base, 331. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+3

I did not find an explicit published acknowledgment that the 2014 comment in A081978 contains a sign error. The proposed correction is mathematically valid and remains appropriate as an editorial correction, but its underlying mathematical content should not be presented as a new discovery.

## **1. Vocabulary**

The search used the following terminology, including alternative formulations intended to retrieve the same object without reference to triangular numbers.

| Concept | Terms and notation |
| --- | --- |
| Figurate numbers | Triangular numbers, triangle numbers, polygonal numbers, figurate numbers, triangular integers |
| Divisor counting | Number of divisors, exactly $n$ divisors, divisor function, divisor-counting function, $\tau(n)$, $d(n)$, $\sigma_0(n)$ |
| Prime factorization | Prime powers, product of two prime powers, two distinct prime factors, $p^r q$, $p^{j-1}q$ |
| Number of divisors | Twice a prime, $2j$, $2p$, $2q$, exactly 6, 10 or 514 divisors |
| Triangular factorization | Consecutive integers, coprime factors, $q(2q\pm1)$, $2p^r\pm1$, $(p^r\pm1)/2$ |
| Alternative number-theoretic vocabulary | Generalized Fermat numbers, generalized Fermat primes, half generalized Fermat primes, generalized half-Fermat primes, odd-base Fermat primes |
| Cyclotomic formulation | $\Phi_{512}(331)/2$, cyclotomic polynomial cofactors |
| Computational number theory | Prime searches, primality testing, probable primes, ECPP, minimum prime base |
| German | Dreieckszahlen, Teileranzahl, Anzahl der Teiler, allgemein halbierte Fermatzahlen |
| French | Nombres triangulaires, nombre de diviseurs |
| Russian | Треугольные числа, число делителей, количество делителей |
| Numerical fingerprints | 514, 331, 256, $331^{256}$, $(331^{256}+1)/2$, 645 digits, 5955749334, 7416010241 |

The most productive alternative vocabulary was ****generalized half-Fermat primes****. It identified prior records that would not necessarily be found in a search restricted to triangular numbers.

## **2. Search log**

### **Counting convention**

The web-search interface returned ranked selections of records, often merging results from several queries without reporting individual hit counts.

- ****NR**** — reliable record count not reported by the search interface.
- ****Blocked**** — the requested resource could not be retrieved; this does not mean zero results.
- ****≥**** — a confirmed lower bound on the number of records examined.
- ****F1–F12**** — findings documented in Section 3.

Queries are grouped into batches where appropriate. Semicolons separate individual queries. This is a reconstructed search log rather than a complete machine-generated execution transcript.

### **2.1. OEIS and numerical fingerprints**

| # | Source | Exact query or retrieval target | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `A081978`; `A081978/internal`; `A081978/list` | 2 accessible views | 2 | F1 |
| 2 | OEIS history | `A081978/history`; `A081978/history?start=0`; `history?seq=A081978` | Blocked | 0 | Unknown |
| 3 | OEIS drafts | `A081978/draft`; `draft/A081978` | Blocked | 0 | Unknown |
| 4 | OEIS linked files | `a081978.txt`; `"A081978" "a081978.txt"` | NR; file blocked | 0 file contents | Unknown |
| 5 | OEIS sequence search, whole displayed sequence | Full numerical query below | Blocked | 0 | Unknown |
| 6 | OEIS sequence search, middle run | `1631432881,120,0,300,0,528` | Blocked | 0 | Unknown |
| 7 | OEIS sequence search, shifted run | `3,0,6,0,28,0,66,36,496` | Blocked | 0 | Unknown |
| 8 | OEIS sequence search, differences | `2,-3,6,-6,28,-28,66,-30,460` | Blocked | 0 | Unknown |
| 9 | External index of OEIS | `site:oeis.org "1,3,0,6,0,28,0,66,36,496"` | NR | NR | Original sequence |
| 10 | OEIS direct cross-references | `A063440`, `A000129`, `A001110`, `A001653`, `A002315`, `A081979`, `A242585`, `A319037`, `A096650`, `A000043` | Mixed access | ≥3 full entries | Related |
| 11 | OEIS author and subject search | `site:oeis.org "triangular" "divisors" "(p^" "Schoenfield" "prime"`; `site:oeis.org "triangular" "divisors" "p^r" "prime"` | NR | ≥5 | F3–F7 |
| 12 | OEIS exact example | `site:oeis.org "514" "331" "divisors"` | NR | NR | F1 |
| 13 | OEIS correction search | `site:oeis.org "A081978" "correction" -Athanor -Kudriashov` | NR | NR | No independent erratum |
| 14 | OEIS alternative terminology | `site:oeis.org "331" "half" "Fermat"` | NR | ≥2 | F2, F5 |
| 15 | OEIS related factorizations | `site:oeis.org "triangular numbers" "product of two prime powers"`; `site:oeis.org "triangular numbers" "both factors" "prime powers"`; `site:oeis.org "triangular numbers" "prime powers" "2q"` | NR | ≥1 | F6 |
| 16 | OEIS prime-family cross-references | `A005383`, `A048161`, `A176116`, `A340480`, `A341210`, `A341224`, `A341229`, `A341230`, `A341211` | Mixed access | ≥3 full entries | F2, F5, F11 |
| 17 | OEIS earlier records | `"A275530" "331" before:2021-01-01` | NR | NR | No additional dated record |
| 18 | OEIS earlier structural result | `"Triangular numbers with two distinct prime factors"`; `A119664`; `site:oeis.org "triangular numbers" "prime powers" "2*a"` | NR | ≥1 | F6 |
| 19 | Plain numerical search, no descriptive words | `"331^256"`; `"514" "331^256" "(331^256 + 1)/2"`; `"5955749334" "7416010241"` | NR | ≥1 | F2 |
| 20 | Numerical fingerprints with terminology | `"331^256" prime`; `"5955749334" "7416010241" prime`; `"331^256+1" prime -site:oeis.org` | NR | NR | F2 |
| 21 | Original comment attribution | `"A081978" "Schoenfield"`; `"A081978" "sign"`; `"514" "331" "triangular" divisors` | NR | NR | F1 |
| 22 | Related OEIS histories | `A275530/history`; `A341234/history` | Blocked | 0 | Exact revision chronology unverified |

Full displayed sequence submitted in row 5:

1,3,0,6,0,28,0,66,36,496,0,276,0,8128,1631432881,120,0,300,0,528,0,38009927549623740385753,0,630,0,33550336,2172602007770041,8256,0,209628,0,3570,0,8589869056,0,2016,0,137438691328,0,3240,0,662976,0,2096128,41616

The main OEIS search and history endpoints were frequently inaccessible, although individual entries and their internal-format pages could sometimes be retrieved successfully. Accordingly, the positive OEIS findings below are substantially stronger than any negative conclusions about other entries.

### **2.2. Mathematical literature and citation indexes**

| # | Source | Exact query | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 23 | zbMATH Open | `triangular numbers divisors`; `site:zbmath.org ("triangular numbers" OR "polygonal numbers") ("divisors" OR "prime powers")` | NR; native search blocked | NR | None specific |
| 24 | arXiv, all years | `triangular numbers divisors` | 25 displayed records | Partial screening | None specific |
| 25 | arXiv, external index | `site:arxiv.org ("triangular numbers" OR "triangular number") ("number of divisors" OR "prime power" OR "divisor function")` | NR | NR | None specific |
| 26 | arXiv, last 24 months | Row 25 query, restricted to approximately 730 days | NR; native advanced search unsuccessful | NR | None specific |
| 27 | arXiv, alternative vocabulary | `half Fermat prime` | 3 | ≥2 | None specific |
| 28 | Google Scholar | `triangular numbers divisors`; `site:scholar.google.com "triangular numbers" "divisors"` | Native search blocked | NR | None verified |
| 29 | Semantic Scholar | `triangular numbers divisors`; `site:semanticscholar.org "triangular numbers" "divisors"` | NR; native search blocked | NR | None specific |
| 30 | OpenAlex | `triangular numbers divisors`; `site:openalex.org "triangular numbers" "divisors"` | NR; API retrieval failed | NR | None verified |
| 31 | Crossref | `triangular numbers divisors`; `site:crossref.org "triangular numbers" "divisors"` | NR; API retrieval failed | NR | None verified |
| 32 | General mathematical index | `triangular numbers exactly divisors twice prime prime power triangular Schoenfield` | NR | ≥5 | F1–F4, F7 |
| 33 | General mathematical index | `"triangular numbers" ("2j" OR "twice a prime" OR "2p" OR "2q") ("divisors" OR "factors")` | NR | NR | Related only |
| 34 | General mathematical index | `"triangular numbers" "exactly" "divisors" "prime" -site:oeis.org`; `"triangular numbers" "2p" "divisors" prime` | NR | ≥1 | F8 |
| 35 | A-number citation search | `"A081978" -site:oeis.org -Athanor -Kudriashov`; `"A081978" "p^r" -site:oeis.org -Athanor` | NR | NR | None independent |
| 36 | A-number error search | `"A081978" "sign" -Athanor -Kudriashov -site:selectdataset.com` | NR | NR | No independent erratum |
| 37 | Cited literature, backward chasing | Pethő, **The Pell sequence contains only trivial perfect powers** | 2 accessible records | 2 | F9 |
| 38 | Cited literature, forward chasing | `"The Pell sequence contains only trivial perfect powers" Petho citations` | NR | Partial screening | None specific |
| 39 | Related divisor sequence | `"A063440" "divisors" "prime" "triangular"` | NR | ≥1 | F8 |

Native citation-index access was inadequate for completing formal forward citation chasing. The search did not reach the requested citation-closure condition of a complete round adding nothing.

### **2.3. Forums, repositories, specialist databases and recent activity**

| # | Source | Exact query | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 40 | MathOverflow | `site:mathoverflow.net ("triangular numbers" OR "triangular number") ("divisors" OR "prime power")` | NR | NR | None specific |
| 41 | Mathematics Stack Exchange | `site:math.stackexchange.com ("triangular numbers" OR "triangular number") ("exactly" "divisors")` | NR | ≥1 full discussion | F8 |
| 42 | SeqFan | `site:list.seqfan.eu "A081978"`; `site:list.seqfan.eu "triangular" "divisors"` | NR | NR | None specific |
| 43 | Wikipedia | `Triangular number`; `Fermat number` | 2 articles | 2 | Background |
| 44 | MathWorld | `site:mathworld.wolfram.com triangular number divisor function` | NR | ≥1 | Background |
| 45 | Erdős Problems | `site:erdosproblems.com triangular numbers divisors` | NR; restricted access | NR | None specific |
| 46 | GitHub | `site:github.com "A081978" -iwasborninbali -Athanor` | NR | NR | None independent |
| 47 | Zenodo | `site:zenodo.org "A081978" -Athanor -Kudriashov` | NR | NR | None independent |
| 48 | Alternative terminology | `"half" "generalized Fermat" "primes" odd base`; `"half generalized Fermat" primes database` | NR | ≥2 | F10 |
| 49 | Alternative terminology with base | `"generalized half Fermat" "331"`; `"half generalized Fermat" "331"`; `"half Fermat" "331" "256"` | NR | ≥2 | F2, F5 |
| 50 | Alternative literature terminology | `"half generalized Fermat primes" arxiv`; `"half generalized Fermat primes" zbmath` | NR | NR | None specific |
| 51 | Possible earlier literature | `"half generalized Fermat primes" "Searching for Very Large Prime Numbers"`; `"Searching for Very Large Prime Numbers" half generalized Fermat author` | NR | Partial screening | No verified statement |
| 52 | Richard Fischer's database | `"Generalized Fermat numbers with odd base" Fischer`; `"GenFermOdd" "331"` | Index accessible; data file blocked | 1 index | F10 |
| 53 | Historical alternative terminology | `"generalized half Fermat primes" "331" before:2021-01-01` | NR | NR | No additional verified record |
| 54 | FactorDB | `site:factordb.com "331^256"` | NR | NR | None specific |
| 55 | PrimePages | `site:t5k.org "331" "256" "Fermat"` | NR | NR | None specific |
| 56 | Mersenne Forum | `site:mersenneforum.org "331" "256" "Fermat"` | NR | NR | None specific |
| 57 | Recent prime research, 730 days | `("half Fermat" OR "half generalized Fermat" OR "generalized half Fermat") (prime OR primality)` | NR | ≥1 full database | F12 |
| 58 | Recent triangular-number research, 730 days | `("triangular number" OR "triangular numbers") ("exactly" "divisors" OR "divisor function")` | NR | NR | None specific |
| 59 | German-language search | `"Dreieckszahlen" ("Teileranzahl" OR "Anzahl der Teiler")` | NR | NR | None specific |
| 60 | French-language search | `"nombres triangulaires" ("nombre de diviseurs" OR "exactement" "diviseurs")` | NR | NR | None specific |
| 61 | Russian-language search | `"треугольные числа" ("число делителей" OR "количество делителей")` | NR | NR | None specific |
| 62 | Recreational mathematics | Project Euler, Problem 12 | 1 | 1 | Different problem |

No Athanor publication or publication by Aleksei Kudriashov was used as evidence of prior art.

## **3. Findings**

### **F1. The original erroneous statement remains visible in A081978**

Error confirmed

****Bibliographic record:**** Amarnath Murthy, **Smallest triangular number with exactly n divisors, or 0 if no such number exists**, The On-Line Encyclopedia of Integer Sequences, A081978, 3 April 2003. Comment by Jon E. Schoenfield, 25 May 2014.

****Identifiers:**** [A081978](https://oeis.org/A081978); [internal format](https://oeis.org/A081978/internal).

****Place:**** Schoenfield's comment, approximately lines 66–77 in the retrieved internal-format page.

****Quotation:****

> q = f3(p^r) = (p^r - 1)/2

The same comment states:

> at n=514, q = f3(p^r), with p=331.

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 1, 21 |
| Status | `read in full text` |
| Relation | Contradicts the proposed corrected formula; the contradiction is an error in the original |
| Date first public | Comment credited 25 May 2014 |
| Revision verification | Retrieved internal record; complete revision history unavailable |

****Assessment:**** Both problematic statements occur together. Substituting $p=331$ and $r=256$ into the printed third form produces a composite integer divisible by four.

The error therefore cannot be explained by a different offset or by a different convention for counting divisors.

### **F2. The same author published the exact corrected 645-digit prime in 2021**

Decisive prior record

****Bibliographic record:**** Jon E. Schoenfield, **Primes p such that (p^256 + 1)/2 is prime**, OEIS A341234, 7 February 2021.

****Identifier:**** [https://oeis.org/A341234](https://oeis.org/A341234)

****Place:**** Definition, Example section, and first sequence term.

****Quotation:****

> (331^256 + 1)/2 = 5955749334...7416010241 (a 645-digit number) is prime, so 331 is a term.

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

The sequence begins:

# **331**

Smallest prime base, A341234(1)

331, 1783, 2591, 2791, 7127, 8443, 9007, 9859, 10133, 10883, …

The entry explicitly establishes that 331 is the smallest prime base for which the expression with the ****plus sign**** is prime. It also identifies this base as A341211(8).

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 14, 19, 20, 49 |
| Status | `read in full text` |
| Relation | Same numerical statement; stronger regarding minimality within the half-Fermat family |
| Date first public | Entry credited 7 February 2021 |

****Assessment:**** This is the most important result of the search. It is not merely an analogous formula: the exponent, base, sign, primality assertion and numerical fingerprint all agree with the Athanor claim.

The author is also the author of the erroneous 2014 comment.

What this entry does ****not**** explicitly establish is that A081978 needs correction or that the resulting triangular number is the minimum over all three possible prime-factor forms.

### **F3. The same author explicitly excluded the minus-sign case for exponent two**

****Bibliographic record:**** Jon E. Schoenfield, OEIS A340865, entry concerning the prime-factor forms of triangular numbers with six divisors, 24 January 2021.

****Identifier:**** [https://oeis.org/A340865/internal](https://oeis.org/A340865/internal)

****Place:**** Comments, classification into cases, particularly Cases 1 and 4.

****Quotation:****

> Case 1: A = k = p^2 and B = (k+1)/2 = q, so q = (p^2 + 1)/2

In Case 4 the author excludes the minus-sign alternative because:

> q == 0 (mod 4), hence q is not prime

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 11, 32 |
| Status | `read in full text` |
| Relation | Same statement for $j=3,\ r=2$; weaker in scope than the general claim |
| Date first public | Entry credited 24 January 2021 |

****Assessment:**** This is more significant than a numerical example alone. It contains the same modular obstruction proposed by Athanor.

The argument extends immediately to every positive even exponent, since every even power of an odd integer is congruent to 1 modulo 8.

The generalization does not require any additional number-theoretic theorem.

### **F4. The same author published all three correct forms for exponent four**

****Bibliographic record:**** Jon E. Schoenfield, **Triangular numbers with exactly 10 divisors**, OEIS A349699, 25 November 2021.

****Identifier:**** [https://oeis.org/A349699](https://oeis.org/A349699)

****Place:**** Comments, lines 25–26; Example section.

****Quotation:****

> q is either 2*p^4 - 1 (e.g., a(1) = 496 = 2^4 * 31) or (p^4 + 1)/2

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

The preceding part of the comment also treats the case $q=2p^4+1$.

The entry supplies concrete examples of all three forms:

| Form | $p$ | $q$ | Triangular number |
| --- | --- | --- | --- |
| $2p^4-1$ | 2 | 31 | 496 |
| $2p^4+1$ | 3 | 163 | 13203 |
| $(p^4+1)/2$ | 3 | 41 | 3321 |

In particular,

$$
3321=T_{81}=3^4\cdot41,
\qquad \tau(3321)=10.
$$

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 11, 32 |
| Status | `read in full text` |
| Relation | Same classification for $j=5,\ r=4$ |
| Date first public | Entry credited 25 November 2021 |

****Assessment:**** The corrected three-form classification is already in the OEIS for another odd prime $j$.

Note the definitional difference: A349699 lists ****all**** triangular numbers with ten divisors in increasing order, whereas A081978 selects only the least triangular number for each divisor count.

### **F5. The minimum base 331 appears in an earlier, independently authored sequence**

****Bibliographic record:**** Walter Kehowski, OEIS A275530, sequence of least positive integer bases for which $(m^{2^n}+1)/2$ is prime, 31 July 2016.

****Identifier:**** [https://oeis.org/A275530](https://oeis.org/A275530)

****Place:**** Definition and data, offset $0$.

****Mathematical transcription of the relevant result:****

$$
a(n)=\min\left\{m\geq1:
\frac{m^{2^n}+1}{2}\text{ is prime}\right\},
\qquad a(8)=331.
$$

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

Since $2^8=256$, this gives precisely the base needed in the claim.

A275530 is stronger than A341234 with regard to the minimum base: it permits arbitrary positive integer bases rather than restricting the search to prime bases.

A second entry confirms the restricted version:

****Bibliographic record:**** Jon E. Schoenfield, **Smallest prime p such that (p^(2^n) + 1)/2 is prime**, OEIS A341211, 6 February 2021.

****Identifier:**** [https://oeis.org/A341211](https://oeis.org/A341211)

Its corresponding value is also $a(8)=331$. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **Comparison of the three equivalent numerical records**

****A275530(8)****

Minimum integer base

# **331**

****A341211(8)****

Minimum prime base

# **331**

****A341234(1)****

First prime base for exponent 256

# **331**

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 14, 16, 17, 49 |
| Status | `read in full text` |
| Relation | Same numerical result; A275530 is stronger in its minimization domain |
| Date first public | Entries credited 31 July 2016 and 6 February 2021 |

****Assessment:**** A275530 is the earliest independently authored OEIS record I located containing the exact numerical result with the correct sign.

It is independent of the lab in authorship. Independence of its underlying computational data from Schoenfield's earlier work could not be established.

Because revision histories were inaccessible, 31 July 2016 should be treated as the credited entry date, not as independently authenticated proof that the particular term 331 was present in the first public revision.

****Apparent disagreements resolved:**** A275530 and A341211 differ at some other indices. For example, at index 3 their respective values are 9 and 13. This is explained by A275530 allowing composite bases. It is not a contradiction.

### **F6. The general structural framework was already recorded in 2006**

****Bibliographic record:**** Greg Huber, **Sign in the term (2q +/- 1) for triangular numbers of the form q* *** *(2q +/- 1) where both factors are primes (or prime powers)**, OEIS A119665, 28 July 2006. Corrections and extensions by M. F. Hasler, 21 April 2015.

****Identifier:**** [https://oeis.org/A119665](https://oeis.org/A119665)

****Place:**** Sequence definition and Example section.

****Quotation:****

> triangular numbers of the form q * (2q +/- 1) where both factors are primes (or prime powers).

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

This formulation predates Schoenfield's 2014 comment.

To avoid confusing its variable $q$ with the variable $q$ in the claim sheet, write Huber's representation as

$$
T_k=u(2u\pm1).
$$

When one of its factors is $p^r$ and the other is a prime $q$, there are four possible arrangements:

$$
q=2p^r-1,\quad q=2p^r+1,
$$

$$
q=\frac{p^r-1}{2},\quad
q=\frac{p^r+1}{2}.
$$

The modular obstruction eliminates the third expression in this four-form list when $r$ is even.

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 15, 18 |
| Status | `read in full text` |
| Relation | General structural framework from which the corrected classification follows |
| Date first public | Entry credited 28 July 2006; examples corrected in 2015 |

****Assessment:**** This is the earliest located record of the relevant structural representation. It is not a verbatim statement of the Athanor claim and does not explicitly perform the even-exponent elimination.

Its scope includes prime-power pairs with other divisor counts and even permits 1 as a prime power. Those differences must be retained when comparing the definitions.

### **F7. Earlier special cases and the importance of the parity restriction**

Two additional Schoenfield entries clarify the scope of the correction.

****Bibliographic record A:**** Jon E. Schoenfield, **Triangular numbers having exactly 6 divisors**, OEIS A292989, 8 December 2017.

****Identifier:**** [https://oeis.org/A292989/internal](https://oeis.org/A292989/internal)

****Place:**** Comments, prime-factor forms.

The entry gives the form $p(2p-1)$ with $2p-1$ a square of a prime. Renaming its prime variables gives the corrected expression

$$
q=\frac{P^2+1}{2}.
$$

For instance, $45=5(2\cdot5-1)=3^2\cdot5$. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

****Bibliographic record B:**** Jon E. Schoenfield, **Triangular numbers having exactly 8 divisors**, OEIS A330809, 11 January 2020.

****Identifier:**** [https://oeis.org/A330809](https://oeis.org/A330809)

****Place:**** Comments, Type 7.

****Quotation:****

> the only term of this type is 351 = 3^3 * 13.

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

Indeed,

$$
13=\frac{3^3-1}{2},
\qquad351=T_{26}.
$$

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 11, 32, 41 |
| Status | `read in full text` |
| Relation | A292989: corrected special case; A330809: related boundary case |
| Date first public | Entries credited December 2017 and January 2020 |

****Assessment:**** The minus-sign form is not universally impossible. It can be valid for an odd exponent.

A330809 does ****not**** contradict the Athanor claim, because its exponent is 3 and the claim concerns $r=j-1$ for odd prime $j$.

The restriction to odd prime $j$, or equivalently to positive even $r$ for the modular argument, is essential.

### **F8. Independent forum discussion uses the same factorization argument**

****Bibliographic record:**** Robert D-B, **How many triangular numbers have exactly d divisors?**, Mathematics Stack Exchange, 7 February 2019. Answer by user `rogerl`, 7 February 2019; comments by Michael Lugo on the same date.

****Identifier:**** [Mathematics Stack Exchange, question 3103932](https://math.stackexchange.com/questions/3103932/how-many-triangular-numbers-have-exactly-d-divisors)

****Place:**** Answer, discussion of the six-divisor case; Michael Lugo's comments referring to A063440.

****Quotation:****

> be prime and the other be the square of a prime

![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

The answer distinguishes the coprime factors according to the parity of the triangular index. The comments identify the multiplicative divisor-count formulas

$$
\tau(T_{2k})=\tau(k)\tau(2k+1)
$$

and

$$
\tau(T_{2k+1})=\tau(2k+1)\tau(k+1).
$$

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 34, 39, 41 |
| Status | `read in full text` |
| Relation | Same proof framework; weaker than the complete general classification |
| Date first public | 7 February 2019 |

****Assessment:**** This is independent, non-OEIS evidence that the underlying method was publicly used.

I did not find in this discussion the explicit correction of A081978 or the example involving 331.

### **F9. Earlier academic literature cited by the original entry concerns a different branch of the problem**

****Bibliographic record:**** Attila Pethő, “The Pell sequence contains only trivial perfect powers,” in G. Halász, L. Lovász, D. Miklós and T. Szőnyi (eds.), **Sets, Graphs and Numbers: A Birthday Salute to Vera T. Sós and András Hajnal**, North-Holland, Amsterdam, 1992, pp. 561–568.

****Identifiers:**** [Author's full-text PDF](https://arato.inf.unideb.hu/petho.attila/cikkek/PELL2_44.pdf); [University of Debrecen bibliographic record](https://tudoster.unideb.hu/en/publikacio/BIBFORM007999).

****Place:**** Theorem 2, page 2 of the accessible manuscript.

The theorem concerns perfect powers in the Pell sequence, including the exceptional nontrivial perfect power $13^2$. The manuscript's theorem and references were inspected. ![](https://www.google.com/s2/favicons?domain=https://arato.inf.unideb.hu&sz=32)arato.inf.unideb.hu+2

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 37–38; original entry's references |
| Status | `read in full text` |
| Relation | Related only |
| Date first public | Published in 1992; accessible manuscript dated later |

****Assessment:**** The Pell literature is relevant to triangular numbers with certain odd divisor counts, particularly when both coprime factors are squares or other perfect powers.

It does not establish, contradict or explicitly correct the sign in the twice-an-odd-prime case. The deeper Pell-equation machinery is unnecessary for the present correction.

### **F10. The object has an established alternative name in computational number theory**

****Bibliographic record:**** Richard Fischer, **Primzahlenserien / Series of prime**, online computational prime database, section **Allgemein halbierte Fermatzahlen**.

****Identifiers:**** [Database index](https://www.fermatquotient.com/PrimSerien/); [main website](https://www.fermatquotient.com/).

****Place:**** First entry in the prime-series index.

****Quotation:****

> Generalized half Fermat primes of odd base the form (B^N+1)/2

![](https://www.google.com/s2/favicons?domain=https://www.fermatquotient.com&sz=32)fermatquotient.com

The corresponding data section is marked as updated on 23 September 2022.

| Field | Assessment |
| --- | --- |
| Discovery | Log rows 48, 52 |
| Status | `read in full text` for the index; `not opened` for the underlying data file |
| Relation | Same mathematical object under alternative terminology |
| Date first public | Original publication date not established; documented update 23 September 2022 |

The particular number in the claim belongs to the family

$$
H_m(b)=\frac{b^{2^m}+1}{2},
\qquad b\text{ odd}.
$$

Specifically,

$$
H_8(331)=\frac{331^{256}+1}{2}.
$$

It also has the cyclotomic representation

$$
H_8(331)=\frac{\Phi_{512}(331)}2.
$$

****Assessment:**** This provides an important alternative search vocabulary and a potential route to earlier computational records.

A275530 links to Fischer's database, making the underlying data file especially relevant. Unfortunately, that file could not be retrieved successfully. I therefore cannot establish whether Fischer's database contained the exact base 331 before the 2014 Schoenfield comment or the 2016 Kehowski entry.

The cyclotomic representation was used for mathematical comparison; a separate exhaustive search under cyclotomic terminology was not completed.

### **F11. The half-Fermat literature contains a further restriction on the exponent**

****Bibliographic records:****

- Jon E. Schoenfield, [OEIS A340480](https://oeis.org/A340480), 31 January 2021.
- Jon E. Schoenfield, [OEIS A341224](https://oeis.org/A341224), 7 February 2021.
- Jon E. Schoenfield, [OEIS A341234](https://oeis.org/A341234), 7 February 2021.

****Place:**** Definitions and comments on the family of primes of the form $(p^{2^m}+1)/2$.

The comments exploit the factorization of $x^r+1$ when the exponent has an odd factor, restricting relevant prime-producing exponents to powers of two. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

| Field | Assessment |
| --- | --- |
| Discovery | Log row 16 |
| Status | `read in full text` |
| Relation | Stronger necessary restriction on the corrected third form |
| Date first public | Retrieved entries credited January–February 2021 |

For the claim's setting $r\geq2$ even, the consequence is particularly useful:

$$
\frac{p^r+1}{2}\text{ prime}
\quad\Longrightarrow\quad
r=2^m.
$$

Consequently,

$$
j=r+1=2^m+1
$$

must itself be a Fermat prime if $j$ is prime.

This explains why the third form can occur only at the particularly restricted divisor counts

$$
n=6,\ 10,\ 34,\ 514,\ 131074,\ldots
$$

among those corresponding to currently familiar Fermat-prime values of $j$. This is a necessary condition, not an assertion that the minimum in A081978 necessarily uses the third form at every such index.

### **F12. The broader prime family is still an active computational research subject**

****Bibliographic record:**** **ECPP via CM**, online primality-proof tables, pzktupel.de.

****Identifier:**** [https://pzktupel.de/Primetables/ECPP-CM.php](https://pzktupel.de/Primetables/ECPP-CM.php)

****Place:**** Entries 667, 669–677 and other rows classified as generalized half-Fermat primes.

One February 2026 entry records the 10,000-digit prime of the form

$$
\frac{33875430588693130699^{512}+1}{2}.
$$

Its classification is:

> Generalized half-Fermat

![](https://www.google.com/s2/favicons?domain=https://pzktupel.de&sz=32)pzktupel.de

| Field | Assessment |
| --- | --- |
| Discovery | Log row 57 |
| Status | `read in full text` |
| Relation | Related only; evidence of recent activity on the broader prime family |
| Date first public | Individual records dated February–April 2026; precise posting dates unverified |

****Assessment:**** Computational work on generalized half-Fermat primes is ongoing.

However, this is not evidence that someone is currently working on the particular correction to A081978. The inspected table concerns much larger primes and does not provide a certificate for the 645-digit number in the claim.

## **4. Independent mathematical verification**

The literature findings were checked against an elementary derivation of the claimed result.

### **4.1. Derivation of the four possible forms**

Write

$$
T_k=\frac{k(k+1)}2.
$$

If $k$ is odd,

$$
T_k=k\frac{k+1}{2}.
$$

If $k$ is even,

$$
T_k=\frac{k}{2}(k+1).
$$

In either case, the two factors are coprime.

For $k\geq3$, both factors exceed 1. Suppose that

$$
\tau(T_k)=2j,
$$

where $j$ is an odd prime. By multiplicativity of the divisor-counting function, the two coprime factors must have respectively 2 and $j$ divisors, in some order.

A positive integer with a prime number of divisors is a prime power. Thus the factors are $q$ and $p^{j-1}$, where $p$ and $q$ are distinct primes.

Set

$$
r=j-1,\qquad x=p^r.
$$

The complete case analysis is:

### **Four possible triangular factorizations**

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20234%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2276%22%20y%3D%225%22%20width%3D%22188%22%20height%3D%2240%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2222%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ETriangular%20number%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2236%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ET%E2%82%96%20%3D%20xq%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2045%20V57%20H83%20V69%20M170%2057%20H257%20V69%22%20fill%3D%22none%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%224%22%20y%3D%2269%22%20width%3D%22158%22%20height%3D%2238%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%239ca3af%22%2F%3E%3Crect%20x%3D%22178%22%20y%3D%2269%22%20width%3D%22158%22%20height%3D%2238%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%239ca3af%22%2F%3E%3Ctext%20x%3D%2283%22%20y%3D%2285%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3Ek%20odd%3C%2Ftext%3E%3Ctext%20x%3D%2283%22%20y%3D%2299%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3Ek(k%2B1)%2F2%3C%2Ftext%3E%3Ctext%20x%3D%22257%22%20y%3D%2285%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3Ek%20even%3C%2Ftext%3E%3Ctext%20x%3D%22257%22%20y%3D%2299%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E(k%2F2)(k%2B1)%3C%2Ftext%3E%3Cpath%20d%3D%22M83%20107%20V118%20H14%20V194%20M14%20141%20H25%20M14%20194%20H25%20M257%20107%20V118%20H188%20V194%20M188%20141%20H199%20M188%20194%20H199%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221.2%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2225%22%20y%3D%22122%22%20width%3D%22137%22%20height%3D%2240%22%20rx%3D%225%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.07%22%20stroke%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%2293%22%20y%3D%22136%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3Ek%20%3D%20x%3C%2Ftext%3E%3Ctext%20x%3D%2293%22%20y%3D%22152%22%20fill%3D%22%2316a34a%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%3Eq%20%3D%20(x%2B1)%2F2%3C%2Ftext%3E%3Crect%20x%3D%2225%22%20y%3D%22175%22%20width%3D%22137%22%20height%3D%2240%22%20rx%3D%225%22%20stroke%3D%22%239ca3af%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.05%22%2F%3E%3Ctext%20x%3D%2293%22%20y%3D%22189%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3Ek%20%3D%20q%3C%2Ftext%3E%3Ctext%20x%3D%2293%22%20y%3D%22205%22%20fill%3D%22currentColor%22%20font-size%3D%2213%22%20text-anchor%3D%22middle%22%3Eq%20%3D%202x%E2%88%921%3C%2Ftext%3E%3Crect%20x%3D%22199%22%20y%3D%22122%22%20width%3D%22137%22%20height%3D%2240%22%20rx%3D%225%22%20stroke%3D%22%239ca3af%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.05%22%2F%3E%3Ctext%20x%3D%22267%22%20y%3D%22136%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3Ek%20%3D%202x%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22152%22%20fill%3D%22currentColor%22%20font-size%3D%2213%22%20text-anchor%3D%22middle%22%3Eq%20%3D%202x%2B1%3C%2Ftext%3E%3Crect%20x%3D%22199%22%20y%3D%22175%22%20width%3D%22137%22%20height%3D%2240%22%20rx%3D%225%22%20fill%3D%22%23dc2626%22%20fill-opacity%3D%22.06%22%20stroke%3D%22%23dc2626%22%2F%3E%3Ctext%20x%3D%22267%22%20y%3D%22189%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3Ek%20%3D%202q%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22205%22%20fill%3D%22%23dc2626%22%20font-size%3D%2213%22%20text-anchor%3D%22middle%22%3Eq%20%3D%20(x%E2%88%921)%2F2%3C%2Ftext%3E%3Cpath%20d%3D%22M219%20201%20L316%20201%22%20stroke%3D%22%23dc2626%22%20stroke-width%3D%221.3%22%2F%3E%3Ctext%20x%3D%22267%22%20y%3D%22229%22%20fill%3D%22%23dc2626%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3EExcluded%20for%20even%20r%20%E2%89%A5%202%3C%2Ftext%3E%3C%2Fsvg%3E)The four arrangements are exhaustive because the coprime factors must be a prime and a power of another prime.

### **4.2. Elimination of the minus sign**

Since $j$ is odd, $r=j-1$ is even and $r\geq2$.

For every odd prime $p$,

$$
p^2\equiv1\pmod8.
$$

Therefore,

$$
p^r\equiv1\pmod8
$$

and

$$
\frac{p^r-1}{2}\equiv0\pmod4.
$$

Moreover,

$$
\frac{p^r-1}{2}\geq\frac{3^2-1}{2}=4.
$$

It is consequently composite.

For $p=2$, the same expression is not an integer.

The complete corrected classification is therefore

$$
\boxed{
q\in\left\{
2p^r-1,\;
2p^r+1,\;
\frac{p^r+1}{2}
\right\}.
}
$$

Subject to the required integrality and distinct-prime conditions, each of these forms also produces a triangular number with exactly $2j$ divisors.

This establishes the general correction independently of all computational examples.

### **4.3. Numerical verification at** $n=514$

For the example in the claim sheet,

$$
j=257,\qquad r=256,\qquad p=331.
$$

Let

$$
x=331^{256},
\qquad q=\frac{x+1}{2}.
$$

Then

$$
T_x=\frac{x(x+1)}2
=331^{256}\frac{331^{256}+1}{2}.
$$

Using the primality of $q$ reported in F2 and F5,

$$
\tau(T_x)=(256+1)(1+1)=514.
$$

The numerical fingerprints agree exactly:

Prime factor q

# **645 digits**

5955749334989591058374136…5042107895128407416010241

Triangular number

# **1290 digits**

Number of divisors

# **514**

The proposed minus-sign expression instead produces an integer divisible by four, so it cannot be the prime factor cited in the 2014 comment.

### **4.4. Independent check of minimality**

There is a subtle distinction between proving that the proposed triangular number has 514 divisors and proving that it equals ****A081978(514)****.

The latter requires ruling out smaller triangular numbers arising from either of the other two forms.

I performed an additional computational check:

| Test | Result |
| --- | --- |
| Prime bases $p<331$ | 66 |
| Admissible integral candidates across the three forms | 197 |
| Candidates proved composite by a base-2 Fermat witness | 196 |
| Remaining candidate proved composite by a base-3 Fermat witness | 1 |
| Smaller bases not ruled out | 0 |

The remaining candidate requiring base 3 was $2^{257}-1$.

The compositeness tests used exact integer modular exponentiation, so a failed Fermat congruence is a rigorous compositeness witness.

A compact reproducible version of the check is:

```
from sympy import primerange, isprime

r = 256
counts = {2: 0, 3: 0}

for p in primerange(2, 331):
    x = p**r
    candidates = [2*x - 1, 2*x + 1]

    if p % 2:
        candidates.append((x + 1)//2)

    for q in candidates:
        for b in (2, 3):
            if pow(b, q - 1, q) != 1:
                counts[b] += 1
                break
        else:
            raise AssertionError((p, q))

print(counts)  # {2: 196, 3: 1}

q = (331**256 + 1)//2
print(isprime(q))  # True
```

For the same base $p=331$, the corrected third form gives the smallest possible factor $q$. For any larger prime base, even the smallest of the three possible expressions produces a larger triangular number.

This proves minimality conditional on the primality of

$$
q=\frac{331^{256}+1}{2}.
$$

****Computational qualification:**** The independent `isprime` test returned true, but for an integer of this size the SymPy implementation relies on a strong probable-prime test rather than producing a formal primality certificate. I did not generate or retrieve such a certificate. The primality assertion is independently documented in the OEIS findings.

## **5. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

****Answer: Yes, its substantive mathematical content is already established or immediately follows from previously recorded results.****

****Confidence: High.****

The findings establish several levels of prior knowledge:

| Component of claim | Prior record |
| --- | --- |
| General triangular prime-power factorization framework | F6, Huber, 2006 |
| Correct plus-sign form for exponent 2 | F7, Schoenfield, 2017 |
| Explicit exclusion of the minus sign by divisibility by 4 | F3, Schoenfield, 2021, exponent 2 |
| Correct three-form classification for exponent 4 | F4, Schoenfield, 2021 |
| Minimum base 331 for exponent 256 | F5, Kehowski, entry dated 2016 |
| Exact 645-digit prime with the correct sign | F2, Schoenfield, 2021 |
| Further restriction to power-of-two exponents | F11 |

I did not locate an earlier publication stating the complete corrected classification for arbitrary odd prime $j$ in precisely the notation of A081978.

Nevertheless, that generalization is elementary and follows directly from the previously recorded structural framework and modular argument. It should not be claimed as a substantively novel mathematical theorem.

### **Q2. Is it already in the OEIS?**

****Answer: Yes, in other entries. The original erroneous comment remains uncorrected in the retrieved version.****

****Confidence: High for published entries; low for pending drafts.****

The three most important entries are:

| OEIS entry | Relevant content |
| --- | --- |
| [A341234](https://oeis.org/A341234) | Exact corrected 645-digit prime |
| [A340865](https://oeis.org/A340865/internal) | Plus-sign form and explicit modular exclusion of the minus sign |
| [A275530](https://oeis.org/A275530) | Earlier record of the minimum base 331 |

A341211, A349699, A292989 and A119665 supply additional support.

I found no explicit published erratum identifying the sign in the 25 May 2014 comment as erroneous. However, the linked data file, revision history and pending draft could not be examined completely. Their contents remain unknown.

****Findings:**** F1–F7, F11.

### **Q3. Is the proposed correction contradicted anywhere?**

****Answer: No mathematical contradiction was found.****

****Confidence: High.****

The minus-sign expression printed in A081978 contradicts the corrected formula, but it is mathematically impossible under the stated assumptions.

The apparently relevant minus-sign example in A330809 uses an odd exponent and is outside the claim's scope.

The different offsets and occasional different minimum bases in A275530, A341211 and A341234 are explained by differences in indexing and whether the base must be prime.

No verified source supplies a competing value of $p$ for the example $n=514$.

****Findings:**** F1, F2, F3, F4, F5, F7.

### **Q4. Is the object known under another name or in another field?**

****Answer: Yes — generalized half-Fermat primes.****

****Confidence: High.****

The relevant family is

$$
\frac{b^{2^m}+1}{2},
$$

for odd bases $b$.

Repeating the principal questions under this terminology gives the following results:

| Repeated question | Result |
| --- | --- |
| Q1: Previously established? | Yes, the exact base and prime are documented. |
| Q2: Already in OEIS? | Yes, particularly A275530, A341211 and A341234. |
| Q3: Contradicted? | No competing numerical result located. |

The oldest original computational source for the particular half-Fermat prime was not established. Richard Fischer's linked data file is an important unresolved lead.

****Findings:**** F2, F5, F10, F11.

### **Q5. Is someone working on it now?**

****Answer: No evidence of current work on this exact correction was located. Related computational research is active.****

****Confidence: Medium for the broader activity; low-to-medium for the absence of exact concurrent work.****

The recent-publication search covered approximately 29 November 2024 to 29 November 2026.

No retrieved arXiv result, indexed GitHub repository, Zenodo record, forum discussion or other independently authored result addressed the exact sign error in the 2014 comment.

Recent ECPP database entries demonstrate ongoing work on generalized half-Fermat primes, including new records dated in 2026.

That work concerns the broader prime family, not the editorial correction.

The negative conclusion cannot be regarded as exhaustive because native scholarly database access was incomplete and not all repositories or unindexed AI-agent collections are discoverable.

****Findings:**** F10, F12; log rows 26, 46–47, 54–58.

## **6. Verdict**

# **known-present**

High confidence in positive prior-art identification; incomplete historical and negative-search coverage.

The mathematical content of the proposed correction is already present in the OEIS: Schoenfield's A341234 explicitly records the identical corrected expression $(331^{256}+1)/2$ and its primality; his A340865 contains the same modular obstruction to the minus-sign form for exponent two; his A349699 contains all three correct forms for exponent four; and Kehowski's A275530 records the minimum base 331 in an entry dated 2016. Huber's A119665 supplies the earlier structural framework from which the general classification follows. Although the exact editorial correction to A081978 was not located, and the complete arbitrary-$j$ statement was not found verbatim elsewhere, the underlying result is not substantively new. ****The appropriate contribution is a correction to an existing OEIS comment, rather than a claim of mathematical priority or a new sequence for the already documented half-Fermat object.****

For the proposed OEIS edit, the most useful supporting references are A340865, A341234 and A275530.

## **7. Not covered**

The following limitations prevent this report from being described as a completed exhaustive prior-art search under every requirement of `LITERATURE-SEARCH.md`.

| Source or requirement | Uncompleted coverage |
| --- | --- |
| A081978 linked data file | The actual file contents were not retrieved. It may already contain the corrected expression or supporting factorization. |
| A081978 revision history | Full revision history unavailable. I could not establish whether the sign was introduced, corrected or restored in an earlier revision. |
| Pending OEIS draft | Inaccessible. Its current contents remain unknown. |
| OEIS native numerical search | Whole-sequence, middle-run, shifted-run and difference queries were attempted but blocked. |
| OEIS cross-references | All identified principal references were attempted, but some individual entries were inaccessible. Recursive cross-reference closure was not completed. |
| A275530 historical revisions | The precise date on which the term 331 first appeared was not independently authenticated. |
| Fischer's prime database | Index retrieved, underlying generalized half-Fermat data file unavailable. Earlier computational priority remains unresolved. |
| zbMATH Open | Native search unavailable; external indexing is an incomplete substitute. |
| Google Scholar | Native search unavailable. |
| OpenAlex, Semantic Scholar, Crossref | Native or API access incomplete; external-index queries do not provide full citation coverage. |
| Citation chasing | Backward and forward searches were undertaken, but the required saturation condition was not reached. |
| arXiv recent search | External date-filtered search performed; native advanced-date retrieval unsuccessful. Not every returned abstract was inspected individually. |
| SeqFan | Indexed archive searched, but complete archive coverage was not established. |
| GitHub and Zenodo | Public indexed records searched; unindexed repositories, private materials and exhaustive native code searches not covered. |
| Specialist prime databases | Targeted searches performed; no authenticated historical record or primality certificate for the exact 645-digit prime retrieved outside the OEIS. |
| Languages | English, German, French and Russian terminology searched. Other mathematical traditions, including Chinese, Japanese, Italian and Polish, not systematically searched. |
| Paywalled literature | Not exhaustively reviewed. |
| Talks and unpublished work | Publicly indexed material only; unpublished talks, private correspondence and inaccessible AI-agent result collections not covered. |
| Search-record accounting | The search interface did not expose reliable per-query record counts. Missing counts are marked NR rather than invented. |
| Independent primality certification | Strong probable-prime test passed; a formal primality certificate was not generated or independently verified. |

### **Final assessment for the Athanor lab**

The unresolved issues concern the historical priority of the numerical computation, whether an explicit erratum already exists, and whether the proposed correction is pending in the OEIS editorial system.

They do ****not**** undermine either the elementary proof of the sign correction or the positive identification of existing OEIS records containing its mathematical content.

The correction is valid, useful and sufficiently supported for an OEIS editorial submission. A claim of original discovery would not be justified by the evidence obtained in this search.
