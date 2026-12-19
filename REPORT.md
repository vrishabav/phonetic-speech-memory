# Phonetic-speech-memory 

Given a history of corrections made by the user to transcripts, identify other
words and phrases the user is likely to want substituted in future transcripts.
It will consider other words around each candidate in the transcript, and the
application currently in use, before deciding to make any substitutions.

Start reading at [One sentence](#7-example-sentence-end-to-end),
[Results](#17-results-and-effect-of-various-options) or [Limitations](#20-known-limitations).
See [RUN.md](RUN.md) to set up. 

--- 

## Contents 

**I. What's wrong with current dictation?** 
1. [What does current dictation give you?](#1-what-does-current-dictation-give-you) 
2. [Problem to solve](#2-problem-to-solve) 
3. [Why not solve it at an earlier stage?](#3-why-not-solve-it-at-an-earlier-stage)
4. [Dictionary](#4-dictionary) 

**II. Terminology** 

5. [Glossary](#5-glossary) 

**III. How it works** 

6. [End-to-end process](#6-end-to-end-process) 
7. [Example sentence end-to-end](#7-example-sentence-end-to-end) 
8. [Key ideas](#8-key-ideas) 
9. [Generating phonetic forms](#9-deriving-phonetic-equivalents)
10. [Learning](#10-learning-new-terms)

**IV. Code** 

11. [Overview of files](#11-overview-of-files) 
12. [Configurable behaviour](#12-overriding-default-implementations-and-other-configuration)
13. [Demonstration application](#13-the-demo)

**V. Testing** 

14. [Levels of testing](#14-the-various-sets-of-test-cases)
15. [Stress tests](#15-stress-tests) 
16. [Unit tests](#16-unit-tests) 
17. [Results](#17-results-and-effect-of-various-options)

**VI. Failures** 

18. [Bugs](#18-bugs-identified)
19. [Test case modifications](#19-amendments-made-to-test-cases)
20. [Known limitations](#20-known-limitations) 
21. [Log of decisions](#21-decisions-made)
22. [Reproducing results](#22-obtaining-the-results)

--- 

# I. What's wrong with current dictation? 

## 1. What does current dictation give you? 

There are broadly two stages: 

**1. Speech recognition.** Turn speech into a series of words. These may well 
not correspond to correct English, and will typically lack any punctuation:

ask adith narayanan to review the pull request before friday

**2. Formatting.** Apply various models to turn this into well-formed prose:

Ask Adith Narayanan to review the pull request before Friday.

**This system takes the outputs of both of these stages as input**, and returns
a (possibly modified) version of the formatted text. It will also return all 
the reasoning used to determine which, if any, changes should be made. It does 
not listen to any speech. 

As well as allowing all input and output to be text (so no microphone required),
this has the advantages: 

- the behaviour can be tested repeatedly, given suitable test cases
- no requirement for a GPU, or large amounts of speech data
- 71% of the 4,000 sentences in the prose test (§15, S2) went no further
than the initial check

## 2. Problem to solve 

Suppose the speaker dictated: 

ask adith narayanan why my aura translated the hindi line incorrectly

There are 2 errors here, neither of which could be corrected by better
recognition of what was actually spoken. 

- `Aadith` should have 2 'a's. The name may well be pronounced identically
with or without the extra 'a', so there may be no information available from
the speech signal. 
- `my aura` should be `Mayura`. Again these may sound alike, but
`my aura` is also a valid English phrase.

In each case, more information is required about the speaker and their
acquaintances and interests. 

Hence we want to build up a 'memory' of words and phrases associated with this
particular speaker, which can be used to correct such errors.

## 3. Why not solve it at an earlier stage?

It seems reasonable to try to incorporate information about, for example, the
user's Contacts, when doing the initial recognition. However: 

- there may be no acoustic information to distinguish `Aadith` from `Adith`.
- biasing the recogniser towards recognising certain words and phrases can cause
it to incorrectly recognise those words elsewhere. For example biasing towards 
`Mayura` might cause the phrase `my aura` to be recognised as `Mayura`.
- as above, the formatter has no knowledge of, say, Contacts, so couldn't
correct `Adith` to `Aadith`. 

So we need some further processing to selectively correct words and phrases,
based on knowledge of this user. Most of the time we don't want to change
anything. 

## 4. Dictionary 

One obvious solution would be a dictionary mapping incorrect to correct forms.
For example: 

    my aura -> Mayura
    adith -> Aadith

Suppose we have an entry for `my aura -> Mayura`, and consider the
following inputs: 

| Input | Dictionary | Correct |
|------------|------------|---------| 
| My aura translated the Hindi line incorrectly. | Mayura | Mayura |
| My aura reading was completely off that day. | Mayura | My aura |
| She wrote "my aura". | Mayura | my aura |
| I had my aura read yesterday. | Mayura | my aura |

Only 1 out of 4 is correct. Arguably all 3 incorrect corrections are worse 
than making no change. The user would then feel obliged to check each
sentence, which is more onerous than correcting the occasional incorrect name.

So a major design goal is to ensure that deciding to leave a word or phrase
unchanged is given as much consideration as deciding to change it. Out of 1911 
cases in our test set, 998 should result in no change. Some of these may still
warrant a suggestion being offered to the user. The 15 'learn' cases check 
various aspects of the state of Memory independently.

--- 

# II. Terminology 

## 5. Glossary 

### 5.1 Input 

**Utterance:** all information available to us about a single dictation. It
consists of: 

| Field | Description | 
|-------|-------------| 
| asr_text | output from ASR | 
| formatted_text | after formatting | 
| app | application in use, eg `com.tinyspeck.slackmacgap` | 
| persona | optionally set by user, eg 'Work', 'Personal' |
| surrounding_text | text around insertion point, if available | 

Code: class `Utterance` in `src/psm/domain/models.py`. 

**Span:** a range of characters within a string, plus the corresponding
substring: `(start, end, substring)`. We use character ranges because when 
substituting one substring for another we want to insert the new string back
into the original string with appropriate surrounding punctuation.

**N-gram span:** all contiguous sequences of 1 to N words in a string. For
example, "ask adith narayanan" gives 6 spans: "ask", "adith", "narayanan",
"ask adith", "adith narayanan", "ask adith narayanan". This allows us to find 
multi-word names, without needing to know in advance the number of words.

### 5.2 Memory 

**Lexeme:** a 'thing' the user has a name for. It may consist of more than one
word. Examples: `Aadith Narayanan`, `#eng-asr`, `theek hai`, `MLOps`. Each
has: 

| Field | Description | 
|-------|-------------| 
| canonical | 'correct' form | 
| kind | eg person, org, product, place, term, code_symbol, handle, phrase |
| variants | other forms seen | 
| guards | conditions precluding use of this Lexeme | 
| bindings | scopes in which this Lexeme applies | 
| instruction | instruction from user | 
| confidence | see below | 
| state | proposed, active, dormant, suppressed, retired | 
| prior | see below | 

Code: class `Lexeme` in `src/psm/domain/models.py`. 

**Variant:** a form which has been seen standing in for the canonical form.
For example, `adith narayanan` is a variant of `Aadith Narayanan`. Each variant 
has an associated **provenance**: 

| Provenance | Description | 
|------------|-------------| 
| observed | ASR produced this form | 
| declared | user told us | 
| generated | we generated it phonetically | 

These are ordered by decreasing 'reliability'. We expect forms actually 
produced by the ASR to be most reliable, followed by those declared by the user,
and finally forms we have generated. This ordering is significant when applying 
the `common_word` guard. 

**Guard:** a condition under which a Lexeme should not be used. Currently:

| Guard | Description | 
|-------|-------------| 
| common_word | surface form is an ordinary English word |
| lexical_context | certain other words appear nearby | 
| semantic_context | model judges sense inappropriate (not currently used) |
| scope | not bound to current scope | 
| verbatim | inside quotes, or code block | 
| user_suppression | user has suppressed this Lexeme across applications |

**Binding / scope:** scope to which a Lexeme, or piece of evidence about it,
pertains. Currently one of `global`, `app` or `persona`. For example, evidence 
received about a Lexeme while using app X will result in a Binding to that app.
This may or may not mean that the Lexeme applies when using other apps - it
depends on the nature of the Lexeme. `#eng-asr` is likely only relevant in
Slack; on the other hand we'd expect a person's name to be spelled the same in
all applications. See §8.4. 

**Tombstone:** record of a deleted or renamed Lexeme, including its old forms.
Deleted Lexemes are marked as retired.

### 5.3 Evidence 

**Observation:** an immutable record of some event. Observations consist of:

| Field | Description | 
|-------|-------------| 
| source | how obtained | 
| before, after | relevant forms | 
| polarity | supports or contradicts | 
| binding | scope | 
| at | date/time | 
| accepted | whether considered real evidence | 

There are 8 sources of Observation, with associated default weights:

| Source | Description | Weight | 
|--------|-------------|--------| 
| declared | user added Lexeme | 3.0 | 
| instruction | user instruction | 3.0 | 
| revert | user undid one of our changes | 2.0 (negative) |
| post_edit | user amended our inserted text | 1.0 | 
| import | imported from external source | 1.0 | 
| dismissal | user declined suggested change | 1.0 (negative) | 
| repetition | user repeated term in their own text | 0.5 |
| ambient | seen in surrounding text | 0.25 | 

Polarity is `supports` if, for example, the user has declared a Lexeme or
amended text to match it, and `contradicts` if, for example, they reverted a
change we made. 

### 5.4 Belief 

**Confidence:** degree of belief that a given Lexeme applies, given a match.
It is calculated from the sums of weights of supporting and contradicting
Observations, both decayed with time, plus the decayed prior. That is, it is a Beta
distribution (see §8.2). So we have: 

    alpha = prior.alpha + sum of decayed weights of supporting Observations
    beta = prior.beta + sum of decayed weights of contradicting Observations
    confidence = alpha / (alpha + beta)

and we also define: 

strength = alpha + beta - 2 

So confidence tells us how strongly we believe the Lexeme applies, while
strength gives an indication of the total amount of evidence for and against.
For example we might have confidence 0.67 based on a single Observation
supporting, and no contradictions; or confidence 0.90 based on 8 supporting and
no contradictions. We would only want to act on the latter.

Weights of Observations decay exponentially over time, with a 90 day half-life.
That is, an Observation is worth half as much after 3 months. `decay =
exp(-ln(2) * age / 90)`. 

**State:** one of the following, depending on current values of confidence,
strength, and time since last use. It is recalculated on load and after an Observation:

| State | Description | Condition | 
|-------|-------------|-----------| 
| proposed | known, but not yet trusted | below threshold |
| active | eligible for application | confidence >= 0.60 and strength >= 1.5 |
| dormant | will only apply on an observed variant | confidence < 0.35, or decay < 0.25 |
| suppressed | a suppression Guard applies | 2 or more reverts in one scope |
| retired | user has deleted | | 

### 5.5 Decision making 

**Candidate:** a Lexeme which may apply to a particular Span in an Utterance.
Associated with it is information on how it was identified and with what
score. 

**Matched via:** one of: `observed_variant`, `declared_variant`, 
`generated_variant`, `canonical`, `phonetic`. Exact matches score 1.00.
Phonetic matches score 1 minus the distance.

**Policy:** a rule returning an opinion as to whether a given Candidate should
be used. Currently 11 policies. Each returns: 

| | | 
|-|-| 
| signal | one of SUPPORT, OPPOSE, VETO, NEUTRAL | 
| weight | a number, ignored if signal is VETO |
| reason | a code | 
| rationale | a sentence | 

A VETO will prevent use of the Candidate, irrespective of signals from other
Policies. No Policy is aware of signals returned by any other. This allows 
Policies to be individually disabled for testing purposes.

**Verdict:** one of APPLY, PROPOSE, ABSTAIN. 

**Reason code:** code indicating why the Verdict was reached. There are currently 
25. All hand-written application cases assert the expected Reason code as well as expected output,
to ensure correct reasoning. 

**Resolution:** information about decision re one Candidate. That is, the 
Verdict, score, Reason code and rationale, replacement if applicable, and
signals, weights and rationales from each Policy. 

**Adjudication:** all information about decisions made re one Utterance,
including Utterance itself, output, Resolutions re each Candidate, whether Gate
opened, cost, and timestamp. An Adjudication is normally logged for each dictation,
regardless of whether any changes were made. 

--- 

# III. How it works 

## 6. End-to-end process 

Various objects and functions described in §5 come into play in the sequence
shown below. There are two main paths through the code, depending on whether we
are processing an Utterance or learning. 

If formatted text is supplied, processing starts at [0]. Otherwise the
configured formatter runs first. The live formatter checks its output
against the ASR text before passing it on to Memory.

```text
User dictates "ask adith narayanan why my aura translated the hindi line incorrectly"
    |
    v
Speech recognition (upstream)
    |
    v
Formatter (passthrough by default)
    |   The optional live formatter receives terms bound to this context
    |   and their instructions. It rejects changes exceeding 34% of the
    |   original token count, ignoring case and punctuation.
    v
[0] GATE
    |   Check spans of 1 to 5 words against exact and phonetic keys.
    |   No matches -> [4], text unchanged.
    v
[1] RETRIEVE
    |   Exact match -> score 1.00. Otherwise compare forms sharing a
    |   phonetic key and keep those within distance 0.34 (§9.3).
    |   For overlapping spans of the same Lexeme, prefer the higher
    |   score, then the longer span. Keep up to 8 Candidates.
    |   No Candidates -> [4], text unchanged.
    v
[2] ADJUDICATE
    |   Apply Policies in order to each Candidate. A VETO ends the
    |   decision for that Candidate. Otherwise sum the weights.
    |
    |   Observed Variant     0.62 plus 0.02 per observation, capped at 0.72
    |   Co-occurrence        0.25 per related term, capped at 0.45
    |
    |   Any VETO                                    -> ABSTAIN
    |   Score >= 0.55 and Lexeme not PROPOSED        -> APPLY
    |   Score >= 0.30                                -> PROPOSE
    |   Otherwise                                    -> ABSTAIN
    v
[3] APPLY
    |   Select longer spans first, skipping overlaps. Replace from
    |   right to left so character offsets remain valid.
    v
[4] RECORD
    |   Log the Adjudication, including decisions to leave text alone.
    v
"Ask Aadith Narayanan why Mayura translated the Hindi line incorrectly." + Adjudication
```

Learning follows an entirely separate path, triggered by different events.

```text
User amends text we inserted or declares a new term
    |
    v
[L1] JUDGE
    |   For post-edits, score only the changed spans (§10).
    |   "Adith" -> "Aadith"          distance 0.04, accepted
    |   "Tuesday" -> "Thursday"      distance 0.49, rejected
    |   Rejected Observations are still logged.
    v
[L2] ATTRIBUTE
    |   For accepted edits, use the specified Lexeme, an exact match
    |   or the nearest match within distance 0.20. Otherwise create
    |   a new Lexeme. Handle instructions, renames and deletes separately.
    v
[L3] APPEND
    |   Append the Observation to the Log.
    v
[L4] PROJECT
    |   Recompute confidence and state from the prior and Log (§8.2).
    |   Add suppression Guards where required.
    v
[L5] REINDEX
        Rebuild the blocking index.
```

## 7. Example sentence end-to-end 

See cases A2-004 and B1-004. Suppose Memory currently contains:

```
Mayura: active, conf 0.75, strength 2.0
variants: my aura (observed 2 times), mayoora (generated)
guards: common_word, lexical_context
```

plus 23 other terms. The user dictates "my aura translated the hindi line
incorrectly" into Slack.

**Formatter:** "My aura translated the Hindi line incorrectly."

**[0] Gate:** Normalise("My aura") = "my aura" exists as an exact-form key,
so the Gate opens.

**[1] Retrieve:** 1 Candidate:

```
span "My aura" -> Lexeme Mayura, via observed_variant, score 1.00
```

**[2] Adjudicate re span "My aura"**

| policy | signal | weight | rationale |
|--------|--------|--------|-----------|
| scope_fit | NEUTRAL | 0.00 | Lexeme is global | 
| exact_variant | SUPPORT | 0.66 | observed_variant, seen 2 times |
| common_word_guard | SUPPORT | 0.30 | "Hindi" and "translated" are nearby |

So total score 0.96 >= 0.55, and no VETO, so Verdict APPLY, reason
context_supported. 

**[3] Apply:** Replace "My aura" with "Mayura".

**Output:** "Mayura translated the Hindi line incorrectly."

--- 

Now suppose the same Memory, same user, but they dictate "my aura reading
was completely off that day" into Mail.

**[1] Retrieve:** 1 Candidate: 

``` 
span "My aura" -> Lexeme Mayura, via observed_variant, score 1.00
``` 

**[2] Adjudicate:** 

| policy | signal | weight | rationale | 
|--------|--------|--------|-----------| 
| scope_fit | NEUTRAL | 0.00 | Lexeme is global | 
| exact_variant | SUPPORT | 0.66 | observed_variant, seen 2 times |
| common_word_guard | VETO | - | "reading" is nearby |

So Verdict ABSTAIN, reason guard_condition_met.

Thus although there is a strong match (0.66) to an observed form, the
common-word guard prevents substitution. Note this is greater than the minimum 
required to APPLY (0.55). 

## 8. Key ideas 

### 8.1 Updating Memory 

There are 3 main 'stores' of information: Lexemes with associated Variants;
Priors; and a Log of Observations. Confidence and state are
recomputed from the Priors plus current Log of Observations (stage [L4]). New 
Observations are appended to the Log (stage [L3]). If a Lexeme is reverted 2 
or more times in the same scope, a Guard is added.

### 8.2 Why use a Beta distribution? 

We want to keep track of how confident we are that a particular Lexeme applies.
It seems natural to just count the number of times we've seen evidence
supporting it, minus the number contradicting. There are at least 3 problems 
with this: 

1. how to treat a revert. Presumably subtract some number, but how much?
2. distinguish between 0.5 because we know little or nothing, and 0.5 because
we've seen roughly equal amounts of evidence for and against
3. how to treat an old Lexeme not seen for some time. Presumably decrease our
confidence, but how? 

All of these are naturally handled using a Beta distribution with a uniform starting prior:

    alpha = 1 + sum of (weight * decay) over Observations supporting
    beta = 1 + sum of (weight * decay) over Observations contradicting
    confidence = alpha / (alpha + beta)
    strength = alpha + beta - 2

So: 

1. a revert simply increases beta. 
2. we can distinguish confidence 0.5 with strength 0, from 0.5 with high
strength. 
3. as time passes and no new Observations are seen, both alpha and beta tend
towards 1, ie towards uniform prior, so confidence tends towards 0.5.

Worked example: 

Suppose we start with a Lexeme, alpha = 5, beta = 1, so confidence = 0.83,
strength = 4. Both reverts are in the same scope.

| Event | alpha | beta | confidence | strength | state | 
|-------|--------|-------|-------------|-----------|-------| 
| start | 5.0 | 1.0 | 0.83 | 4 | active | 
| + 1 post-edit, weight 1 | 6.0 | 1.0 | 0.86 | 5 | active |
| + 1 revert, weight 2 | 6.0 | 3.0 | 0.67 | 7 | active |
| + 1 revert, weight 2 | 6.0 | 5.0 | 0.55 | 9 | suppressed |
| 365 days later | 1.30 | 1.24 | 0.51 | 0.54 | suppressed |

After 1 year, with no further sightings, confidence has decreased to about
0.51. The Guard added after the 2nd revert still applies.

### 8.3 Decision = stack of 11 independent policies 

Each returning a signal, weight, reason code and rationale. Three key 
properties: 

- **None sees the output of any other.** All are given only the candidate
and context, so no policy is sensitive to the absence of any other.
- So an ablation corresponds to simply omitting one or more policies from
the list. For example, omitting `common_word_guard` costs 16 passes
on the 69 hand-written cases (§17).
- The first VETO ends the decision and determines the reason reported.
Vetoes that can cheaply decide an issue come first.

One file per broad family of policies, all under `src/psm/engine/policies`.
The list of policies to apply is defined in `src/psm/config.py`.

### 8.4 Binding relates to source of information about a lexeme

It's worth describing this at some length, because for most of the life of
the project it was implemented incorrectly, with disastrous consequences.

Observations can be tagged with the application in use when the information
was obtained. So for example corrections made via Slack would all bind to
Slack. There is nothing wrong or surprising in that. However, originally the 
system vetoed any candidate with a different binding to the current
application, on the grounds for example that a Slack handle would be wrong
when addressing an email. This turns out to be wrong in all but a few cases,
as it treats a fact about how the user happened to spend part of an afternoon
as a general fact about the world. For example, suppose you first saw and 
corrected someone's name in an email: 

``` 
Shreya Menon active conf 0.75 bound to com.microsoft.Outlook
variants: shreya menon (observed 2x), shreya menan (observed 2x)
``` 

If you then dictate *"ask shreya menan for the revised quote"* into Slack,
there is an exact match for the mis-heard form of name. The original 
implementation would leave this uncorrected as **"Shreya Menan"**. That is, 
it knew the correct name and form, but would refuse to supply it merely
because a different application happened to have focus at the time! From the 
user's point of view, the system had forgotten this person's name.

So there are really two distinct questions: 

| Question | Answered by | 
|----------|-------------| 
| Is the lexeme appropriate at all in this context? | scope, but only if intrinsic to type of lexeme |
| If there are competing lexemes, which did the user intend? | conflict |

A lexeme has an intrinsic binding if it **refers to an entity that only
exists within a particular application**. Examples: a Slack channel name 
such as `#eng-asr`; a code symbol representing some deployment target in a
team's set of tools. So writing `#eng-asr` or `prod` in an email would be
incorrect, and not something to be corrected to another form. But for almost 
all other types of entity - people, companies, products, locations, phrases
and so on - there is no reason why the preferred form should not apply
regardless of application. 

So now `scope_fit` vetoes only for out-of-scope lexemes of type `handle` or
`code_symbol`. For other types a matching non-global scope will add 0.18 to the
score; a non-matching one neither adds nor subtracts. Of course all the
work required to separate competing lexemes with similar sounds will continue
to be done by the conflict policy, irrespective of application.

Some examples: 

| Dictated | Application | Expected answer | Reason | 
|-------------------------------|-------------|-----------------------------|--------| 
| ask shreya menan for... | Slack | **Shreya Menon** | as above |
| i posted the trace in... | Mail | (no change) | `#eng-asr` is a Slack channel |
| ask shreya to send... | Slack | (no change) | two people answer to 'Shreya', only one in scope |

It would be tempting, in the last case, to take advantage of the scope and
prefer one over the other. But there is no reason to suppose that just because
one person is in scope, that is who the user intended to refer to. So again 
this would amount to little more than flipping a coin. And substituting the 
wrong person's name in a message to someone else would probably be the worst
error the system could make. 

**Impact.** There were 69 tests asserting that a scope mismatch should result
in no change, for a wide variety of lexeme types. The 3 tests for app-native
lexemes still expect no change. The other 66 now expect a correction and
form the scope_carryover family. One additional hand-written test,
**A15-001**, has been added, flagged `authored_before_engine: false` as it
arose as a result of incorrect behaviour. All these are described in more 
detail in §19. 

**Why not noticed earlier?** All these tests were generated from the same
misunderstanding as was implemented in the code, so naturally passed. It took 
someone dictating a number of examples, and commenting "that's obviously wrong"
on one of them, to draw attention to the problem.

Code: `src/psm/engine/policies/context.py`. 

## 9. Deriving phonetic equivalents 

To enable, for example, `Aadhith` to be recognised as a possible mishearing
of `Aadith`, the formatted text is subjected to a series of transformations:

### 9.1 Collapse to lower case, remove most punctuation, collapse runs of white space

Hyphens, apostrophes and Indic combining characters are retained (§9.4).

### 9.2 Fold together various equivalents 

Various phonemes are not distinguished in written English, or at least not
consistently, so there may be a number of valid spellings for a given Indian
name. Examples: 

Vishwanathan, Viswanathan, Vishvanathan 
Aadith, Adith, Aadhith 
Tanvi, Thanvi, Tanwi 
Patil, Phatil 

and so on. Various phonemes tend to correspond fairly consistently to one or
more English letters or combinations thereof: 

| Phonemes | Typical English letters | 
|----------|--------------------------| 
| aspirated consonants | kh, gh, th, dh, bh, or k, g, t, d, b |
| p, ph, f | p, ph, f | 
| various sibilants | sh, s, zh |
| long vowels | aa, ee, i, oo, u | 
| v, w | v, w | 
| final 'a' | a, (none) | 
| i, y | i, y | 

So by applying suitable rewrite rules many equivalent forms of a name can be
reduced to a single canonical form. For example: 

``` 
fold("phatil") == fold("patil") == "patil" 
``` 

Obviously this will 'mis-spell' many English words, for example "the" → "t",
but this doesn't matter since both input and candidate will be subjected to the
same transformations. 

Code: `src/psm/adapters/phonetics/indic.py`. 

### 9.3 Compute one or more Metaphone keys; use to restrict set of candidates

It would be impractical to compare an input span against all known lexemes
(367 in the largest test persona), so instead each is indexed under one or more keys derived from
its phonetics. For phonetic retrieval only lexemes sharing at least one key with the input are
considered. This typically reduces the number to be compared from hundreds to a
handful.

The keys are computed from the folded form, and consist of keys for the whole
phrase, for each individual token, and for consonant skeletons of at least 3 letters. A minimum
length of 2 is imposed on keys.

Lexemes sharing one or more keys with the input are then scored as to how
close a match they are, using a weighted sum of 3 measures:

``` 
0.40 * Jaccard similarity of sets of Metaphone keys
+ 0.35 * Jaro-Winkler similarity (favours agreement at start of word)
+ 0.25 * normalised indel similarity
``` 

Code: `src/psm/adapters/phonetics/dmetaphone.py`. 

### 9.4 Native scripts 

Much of the above applies equally well to text in any of the native Indian
scripts. Vowel lengths, presence or absence of aspiration, and so on, are all
features that may be omitted or misrepresented when writing a name.

The scripts used here follow the ISCII layout, with most corresponding
consonants at the same offset within each 128-character block. So one
table of equivalents suffices for all scripts, applied with an appropriate
offset: 

| Script | Base of 128-char block |
|--------------|--------------------------| 
| Devanagari | 0x0900 | 
| Bengali | 0x0980 | 
| Gurmukhi | 0x0A00 | 
| Gujarati | 0x0A80 | 
| Odia | 0x0B00 | 
| Tamil | 0x0B80 | 
| Telugu | 0x0C00 | 
| Kannada | 0x0C80 | 
| Malayalam | 0x0D00 | 

The text is transliterated into a rough phonetic equivalent in Latin script,
and then subjected to exactly the same series of transformations and tests as
Latin script.

Three points worth mentioning: 

- A consonant unadorned by vowel marks generally has an implied 'a' following
it, but not always. For example, the code generates "kamala" and "kml" for
कमल. The best match is selected later.
- Various letters are ambiguous as to pronunciation, in particular ब/व may be
read as b or v. All combinations are generated. To avoid generating an 
excessive number of variants (since this is a blocking function), no more
than 3 ambiguous letters will be considered per input span.
- The standard Python definition of a word character does not include various
combining marks used to indicate vowels and other modifications. So for 
example `शर्मा` would split into 2 tokens, `शर` and `म`, and replacing the
first with the correct form would leave the second dangling. This produced a 
visible error, see §18. 

As a special case, a candidate in native script may match a lexeme recorded
with a Latin script canonical form. This allows recognition that two references 
to the same person may be equivalent, even if one is in native script. However 
replacing a word in native script with one in Latin script is vetoed. Correcting 
the spelling of a name is one thing, changing the script in which it is
written quite another. 

Code: `src/psm/adapters/phonetics/indic_script.py` and 
`src/psm/engine/policies/script.py`. 

### 9.5 No external dictionary or pronunciation data 

All the above transformations and key computations are performed on demand,
both for indexing and at query time. So there is no need for any external data
source listing pronunciations, and no network access is required. As a bonus, 
the results are deterministic given the input string.

## 10. Learning new terms 

As mentioned above, nothing done as a result of processing a dictation will
alter Memory. There is a separate code path invoked to learn new terms, which
is governed by one simple rule: 

> Only treat an edited portion of text as a potential new spelling if it
> bears a reasonable phonetic resemblance to the text it replaced.

Otherwise every edit made purely to improve style and presentation of the
finished message would be taken as evidence for a new term.

Only the edited portion of text, not the whole string, is compared against
the original. This is important, as otherwise for example editing "ship it on
Tuesday" to "ship it on Thursday" would give a distance of only 0.27, due to the
long common prefix, whereas comparing just `Tuesday` against `Thursday` gives
a higher distance of 0.49, correctly indicating a significant change of
meaning. Insertions and deletions of whole words are rejected for post-edits.

Three types of edit are treated specially:

- **Instructions** such as "always write it Aadith, two a's". The term to be
associated with the instruction is inferred as follows: if the edited text
includes quoted material, take that. Otherwise prefer capitalised, hyphenated,
non-ASCII or tagged words, taking the longest eligible word. The instruction is stored
verbatim with the lexeme, since it will be included verbatim in prompts to the
formatter. 
- **Renames**. If a declaration specifies an existing lexeme by ID but differs in
form, the existing lexeme is renamed, retaining the old form as a variant.
In addition a tombstone is created recording the old form, so that future
occurrences continue to resolve correctly. 
- **Deletions**. Creating a tombstone recording the deleted lexeme, so that
future occurrences do not result in it being re-learnt.

Code: `src/psm/engine/learner.py`. 

--- 

# Part IV - description of source files 

## 11. Overview of files

``` 
src/psm/
  domain/ definitions of terms, types, and so on. Does not read or write.
  ports/ interfaces to be implemented elsewhere.
  adapters/ implementations of above. Also phonetics, memory, time.
  engine/ main decision-making logic
  api/ FastAPI server
  seed.py seeds initial set of known terms
  cli.py command line interface
migrations/ Alembic revisions to create database tables
evals/ various test cases and harnesses, plus expected results
tests/ unit tests 
``` 

**domain** 

- `enums.py` enumerates various sets of values used throughout, for example
sources of observation, states of a lexeme, types of verdict, signals,
reason codes, and so on.
- `models.py` defines immutable data types corresponding to most of the
concepts described in §5.

**ports** 

Seven modules defining 11 Protocols.

| Port | Implementations | 
|------------|------------------| 
| clock | `clock.system`, `clock.frozen` | 
| phonetics | `phonetics.dmetaphone`, `phonetics.null` | 
| index | `index.inmemory` | 
| store | `store.sqlite`, `store.memory` | 
| llm | `llm.stub`, `llm.sarvam`, `llm.cassette` | 
| formatter | `formatter.passthrough`, `formatter.llm` | 
| policies | any combination of the 11 defined | 

The appropriate implementations are selected by name and instantiated by
`Engine.build`. 

**adapters** 

| File | Contents | 
|---------------------|----------| 
| `clock/*` | current time, and fixed time for repeatable results |
| `phonetics/indic.py`| fold various equivalent spellings to one (§9.2) |
| `phonetics/indic_script.py` | map 9 Indic scripts to approximate Latin equivalent (§9.4) |
| `phonetics/dmetaphone.py` | compute Metaphone keys and compare (§9.3) | 
| `index/*` | various indexes over set of candidates, including by phonetic keys |
| `store/*` | interface to database of observations | 
| `llm/*` | interface to LLM. Stub always abstains, and requires no network access. |
| `formatter/*` | interface to formatter. `passthrough` used for testing. |

**engine** 

| File | Contents | 
|--------------------|----------| 
| `text.py` | functions to split text into tokens and n-grams, identify protected regions, compare case, splice in replacement text |
| `projector.py` | apply observations to derive current state of Memory (§8.1, 8.2) |
| `learner.py` | decide whether and how to update Memory with an observation (§10) |
| `guards.py` | generate guards against replacing ordinary English words |
| `policies/*` | implementations of 11 policies: `suppression.py` (`suppression`, `verbatim`); `context.py` (`scope_fit`, `common_word_guard`, `cooccurrence`); `lexical.py` (`already_canonical`, `exact_variant`, `phonetic`); `script.py`; `conflict.py`; `recency.py` |
| `adjudicator.py` | apply policies to one candidate, sum weights, make decision |
| `applier.py` | splice in replacements | 
| `engine.py` | top-level functions to build an Engine, handle a dictation, dictate, and observe |

**api** 

- `app.py` defines various end-points corresponding to operations the engine
can perform. Uses FastAPI. 
- `schemas.py` converts domain objects to JSON for the API.
- `ui.py` generates single HTML page with all required CSS and JavaScript
included, to avoid any dependencies on external CDNs or other servers.

**evals** 

- `data/` contains: 
- `tier_c_application.jsonl` 69 hand-written test cases 
- `tier_c_learning.jsonl` 15 hand-written test cases relating to state of
Memory 
- `tier_d_generated.jsonl` 1842 automatically generated test cases 
- `persona_seed.json` definition of 24-term persona 
- `personas/` further personas used when generating automatic tests
- `gen/` functions to generate automatic tests 
- `harness.py`, `learning.py`, `generated.py` to run each set of tests
- `stress/` functions and harness to run various stress tests
- `explorer.py` to generate single HTML page summarising results
- `schema/case.schema.json` JSON Schema against which each hand-written test case is
validated 
- `results/` directory containing all currently saved results

## 12. Overriding default implementations, and other configuration 

The components below can be overridden, and various other parameters set, either via
environment variables or a `.env` file. See `src/psm/config.py`. 

| Parameter | Default | Other values | 
|-----------|---------|--------------| 
| clock | `clock.system` | `clock.frozen` | 
| phonetics | `phonetics.dmetaphone` | `phonetics.null` | 
| store | `store.sqlite` | `store.memory` | 
| index | `index.inmemory` | | 
| llm | `llm.stub` | `llm.sarvam`, `llm.cassette` | 
| formatter | `formatter.passthrough` | `formatter.llm` | 
| policies | list of 11 | any subset | 

Four tests check not only that each alias resolves to an implementation, but
that the Engine behaves appropriately when so configured. It turns out one 
did not, and so all the result files contained details of a component that was
never actually invoked (see §18, bug 9). 

A number of other parameters are set in this file:

| Parameter | Value | Effect | 
|-----------|-------|--------| 
| retrieval_max_distance | 0.34 | maximum phonetic distance for a lexeme to be considered a candidate |
| apply_score | 0.55 | minimum combined score to APPLY | 
| propose_score | 0.30 | minimum combined score to PROPOSE | 
| activation_confidence | 0.60 | minimum confidence to become ACTIVE | 
| activation_strength | 1.5 | minimum total strength to become ACTIVE |
| dormancy_confidence | 0.35 | confidence below which a term becomes DORMANT |
| decay_half_life_days | 90 | half-life of strength of an observation |
| learn_max_phonetic_distance | 0.45 | maximum phonetic distance for an edit to be treated as respelling |
| reverts_to_suppress | 2 | number of reverts in one scope to create suppression guard |

As part of the experiments described in §15, `apply_score` was varied between
0.35 and 0.80, with best results at 0.50 and 0.55, both 68/69 correct. 0.35
gave 65/69, 0.60 66/69. `retrieval_max_distance` was varied between 0.20 and
0.50, with 0.34, 0.38 and 0.42 all giving 68/69. All these figures relate to the
hand-written set of 69 test cases.

## 13. The demo 

`make serve` starts a FastAPI server listening on port 8000 (overridable)
serving the JSON API as well as a single HTML page. There are no dependencies 
on any other servers to fetch CSS, JS or other resources.

The page consists of 4 tabs: Dictate, Dictionary, Memory, Evaluation.

**Dictate** shows the text as it would appear to the recipient, with a drop-
down to select target application. The result of invoking the Engine is 
displayed below, showing: 

- the text as modified by applying Memory 
- a badge indicating CHANGED, PROPOSED or LEFT ALONE
- the original text struck out if changed
- the time taken and state of the gate
- a list of all policies that returned a non-default result, together with
reason 

Note there is only one box to type the dictation into. The API accepts
2 inputs, because for the purposes
of measuring the effect of applying Memory alone, the formatted version is
fixed. However Memory only ever sees the formatted version (`utterance.formatted_text`
is used by `Engine.handle` and the policies), so
there seemed little point asking the user to type 2 versions of essentially
the same thing. Just to check, various calls were made passing different values
for `utterance.asr_text`, including nonsense and the empty string, and in all
cases identical results and reason codes were returned. So the box to type the 
ASR version is hidden behind a disclosure triangle, labelled to this effect.
If left blank, the main text is sent as `asr_text` and the formatter runs.
Supplying both versions bypasses the formatter.

The resulting text is editable, so the user can make corrections in situ.
These are POSTed back as observations with extent='utterance', and so only
affect the portion actually changed. The term or terms so altered are shown,
together with the competing term if any, the phonetic distance, and any
changes to Memory. The same dictation is then re-run, so the user sees the
effect of the change. If the verdict was PROPOSE, an additional strip appears
showing the proposed change, with a button to accept it. A single button
reverts the changes made in a dictation. If a term is reverted twice in
the same scope, a suppression guard is created.

**Dictionary** allows terms to be taught, by specifying a term or an
instruction. No selection is required as to type of evidence, since there are
only 2 buttons to press, corresponding to the only 2 actions a user is
likely to want to perform: teach a new term, and specify a rule. It is then 
straightforward to infer the appropriate source. Terms so taught can of course 
be used immediately. The current contents of Memory can be examined under the
**Memory** tab. 

**Evaluation** displays results of running against the various sets of test
cases. 

If there is no database, the first request for memory will create it.
The demo loads the seed persona in memory if empty. Any errors
are returned as JSON, and also displayed prominently at the top of the page.
This avoids returning a generic message about something going wrong with the
user's request. 

There is no facility to record a dictation via a microphone.

8 useful examples are provided, which load appropriate text into the Dictate
box and run the Engine. 3 of these are examples where no change should be made.

The full set of 69 hand-written and 1842 generated test cases can be browsed
at `/explorer`. The 15 test cases relating to learning are at
[`learning.jsonl`](evals/results/baseline/learning.jsonl). 

---

# Part V - results

## 14. The various sets of test cases 

As described above, there are broadly 3 sets: to test behaviour given various 
inputs and states of Memory; to test state of Memory following various
observations; and a large number automatically generated to exercise as wide a
range of inputs and circumstances as practicable. Results of running against 
each are reported separately in §17. 

### 14.1 Types of test 

Each test case is assigned a `class` indicating broadly what area it is
expected to test. A number have been added as a result of failures under
stress test conditions, see §15. 

There are 3 possible outcomes for a candidate: APPLY a change, PROPOSE a
change, or ABSTAIN and record reasons. 

#### A: Tests where some change is expected 

| id | Class | Example ASR, formatted | Expected change | Reason |
|----|-------|------------------------|-----------------|--------|
| A1 | `homophone_spelling` | Adith Narayanan | Aadith Narayanan | names likely to be pronounced identically |
| A2 | `real_word_hijack` | my aura | Mayura | common words with similar sounds |
| A3 | `segmentation` | grad cam · vani gateway | Grad-CAM · vaani-gateway | knowledge of word boundaries |
| A4 | `casing` | i i t madras | IIT Madras | and to change NPM to npm at start of sentence |
| A5 | `acronym_collapse` | r l h f · z d r | RLHF · ZDR | sequences of spoken letters |
| A6 | `sigil_handle` | hash eng asr | #eng-asr | channel name |
| A7 | `preferred_exonym` | Bangalore | Bengaluru | user's preference |
| A8 | `standing_instruction` | Vani Gateway | vaani-gateway | known variant |
| A9 | `script_preference` | thik hai | theek hai | user may prefer one script over another for a particular term |
| A10 | `multi_token_span` | shreya bhattacharya | Shreyaa Bhattacharya | span of more than one token |
| A11 | `revival` | Rukmani Iyer | Rukmini Iyer | dormant term, but exact match on an observed variant |
| A12 | `conflict_resolved` | Shreya Bhattacharya | Shreyaa Bhattacharya | one of 2 competing terms preferred over the other |
| A13 | `unseen_mishearing` | Aadhith Narayanan | Aadith Narayanan | retrieved phonetically |
| A14 | `indic_script` | मिरा शर्मा | मीरा शर्मा | various features of Indic scripts, handled as for Latin script |
| A15 | `scope_carryover` | Shreya Menan, dictated in Slack, known from Mail | Shreya Menon | as for other names |

#### B - classes under which the memory should make no change

| id | Class name | Description | Action | 
|----|------------|-------------|--------| 
| B1 | `common_word_sense` | Name "Mayura" is known. User dictates "My aura reading was completely off that day." | ABSTAIN; "reading" indicates the ordinary sense |
| B2 | `ambiguous_conflict` | 2 people known, with similar-sounding names, nothing to disambiguate. | ABSTAIN; there is no basis on which to choose one over the other |
| B3 | `weak_evidence` | Name seen only once, never again. | PROPOSE; ie bring to user's attention, make no change |
| B4 | `scope_mismatch` | Slack handle applied in an email. | ABSTAIN; nothing to apply to |
| B5 | `already_canonical` | Text as output by formatter is already "MLOps". | ABSTAIN, and make no call to model |
| B6 | `phonetic_stranger` | ASR gives "Kevin". | ABSTAIN; no candidate |
| B7 | `unknown_term` | Name not previously seen. | No automatic edit |
| B8 | `suppressed_by_revert` | User has reverted this correction 2 or more times in one scope. | ABSTAIN; negative evidence outweighs positive |
| B9 | `verbatim_region` | Dictating verbatim text, eg quotation, or code. | ABSTAIN |
| B10 | `dormant_unsupported` | Name not used recently, and no supporting evidence. | ABSTAIN |
| B12 | `not_phonetic` | eg 2 crore → ₹2 Cr. | ABSTAIN (`below_threshold`) |
| B13 | `near_threshold` | Match just below threshold. | ABSTAIN (`no_candidate`) |
| B14 | `wrong_referent` | "IIT Madras" known, user says "IIT Delhi". | ABSTAIN |
| B15 | `no_candidate` | Nothing in input resembles any known name. | ABSTAIN at gate; 0 tokens expended |
| B16 | `sound_alike_common_word` | "WER" known; text contains "were". | ABSTAIN; similar sound alone is insufficient |
| B17 | `sound_alike_common_phrase` | "Ishaan" known; text contains "is an". | ABSTAIN; sequence of common words is just that |
| B18 | `script_shift` | Devanagari matches Latin name on file. | ABSTAIN; correct spelling errors only |

B16 and B17 arose from running against 4,000 sentences from Python docstrings
with 367 terms in memory.

C13 used to be B11. As it stands it means "don't learn anything new", whereas
the original intent was "don't apply anything you know". The latter behaviour is 
now controlled separately. 

#### C - classes to test learning of new information

These tests check the state of memory after an observation, including cases
where no change should occur.

| id | Class name | Description | Change to state of memory |
|----|------------|-------------|-----------------------------| 
| C1 | `learn_from_edit` | "Adith Kulkarni" corrected to "Aadith Kulkarni". | Add "Adith Kulkarni" as variant of lexeme, set state to PROPOSED |
| C2 | `reject_rewrite` | "Ask Aadith" rewritten as "Please ask Aadith when he's free" | None; not a phonetic variant |
| C3 | `learn_declared` | Name declared by user | Set state to ACTIVE (n=1) |
| C4 | `activation_threshold` | Corrected to same name 2 times, within 1 scope | Set state to ACTIVE |
| C5 | `cross_scope_activation` | Corrected to same name 2 times, in different scopes | Set state to ACTIVE |
| C6 | `revert_penalty` | User reverts correction | Decrease confidence; log revert as evidence |
| C7 | `suppression_on_repeat_revert` | As above, 2 or more times in one scope | Create suppression guard |
| C8 | `instruction_signal` | Instruction from user, eg always spell with 2 a's | Store instruction and activate term |
| C9 | `ambient_weak` | Name appears only in surrounding text on screen | Create a PROPOSED term |
| C10 | `supersession` | Canonical name changed | Add tombstone with reason supersession; original name still resolves |
| C11 | `casing_only_edit` | Correction changes case only | Add observed variant to the existing term |
| C12 | `deletion` | User forgets name | Add tombstone with reason user_delete; name does not automatically become current again on re-observation |
| C13 | `learning_disabled` | Learning switched off for this lexeme | No new variant learned; has no effect on application of known variants |

#### Reasons 

As indicated above, each decision will be associated with one or more reasons.
It is useful to be able to see, for example, the success rate against all rows
with a particular reason, and hence identify any problem areas.

**APPLY**: exact_observed_variant, phonetic_high_confidence, context_supported, 
declared_by_user, standing_instruction 

**PROPOSE**: single_observation, below_activation_threshold, scope_unproven, 
conflict_needs_user 

**ABSTAIN**: no_candidate, common_word_guard, guard_condition_met, 
ambiguous_conflict, superseded_by_longer_span, already_canonical, 
dormant_without_support, out_of_scope, semantic_mismatch, verbatim_region, 
suppressed, not_phonetic_change, learning_disabled, below_threshold, 
wrong_referent, script_mismatch 

### 14.2 Hand-written application tests 

Each test specifies an ASR transcript and corresponding formatted text, together
with the application in use and any overrides to be applied to memory. A test is
deemed successful if the resulting text and primary reason match expectations, and
any required suggestion is made and the model-call budget is met.
Out of 69 tests, 37 expect some application, 30 no application, and 2
a suggestion only. 

11 application and 1 learning test were added post-implementation. A check is 
made that no more than 20% of the total number of tests in the 2 files are so
flagged. The current proportion is 12 out of 84, ie 14.3%.

### 14.3 Learning tests 

These (15 in number) test various additions and other modifications to memory
following some event. For example adding a new variant, decreasing confidence
on revert, logging a deletion. Any unknown keys in the expected 
memory_delta dictionary cause failure. 

### 14.4 Generated tests 

Generated from sets of known spellings and rules describing likely
mishearings, combined with a range of template sentences. Five personas are 
used: 3 from the stress tests, plus indic_native and latin_only. The
last 2 allow generation of tests involving names in Indic scripts and
cross-script mishearings. 

| Family name | No of tests | What varies | 
|---|---|---| 
| known_variant | 305 | Known variants |
| unseen_mishearing | 306 | 20 rules describing common mishearings when transcribing names in Latin script. Each test tagged with generating rule. | 
| indic_known_variant | 84 | Known variants, 9 scripts |
| indic_unseen | 115 | 9 scripts. Mishearings generated by applying fixed offsets to characters. |
| ordinary_prose | 500 | Sentences from Python docstrings (§15). |
| unknown_name | 120 | Names not associated with any persona |
| ordinary_word_sense | 60 | Words used with normal English meaning only |
| already_canonical | 144 | Text as output by formatter is already correct |
| verbatim_region | 99 | Incorrect form of known name embedded in quoted text |
| scope_carryover | 66 | Name applicable to a particular person, used elsewhere |
| scope_mismatch | 3 | Name applicable to an app, used elsewhere |
| script_shift | 40 | Devanagari name; Latin name on file |

There are 1,842 tests in total, comprising 1,709 unique combinations of input
fields when all fields including persona and app are considered. All duplicates 
are due to re-use of sentence templates. The 120 tests testing unknown names 
comprise 60 unique sets of inputs; the 60 testing ordinary word senses 15; and
the 40 testing script shifts 12. Hence there are 833 unique combinations of 
inputs expecting no application. Statistics quoted below are calculated on the 
full 1,842 rows. 

### 14.5 Viewing results 

`make explore` will generate a single HTML page summarising results for both
tiers. Details of all hand-written application tests, including input data, output and
diff, full decision trace and state of relevant parts of memory at decision
time; and summary statistics for generated tests, with option to drill down by
family, script, rule, pass/fail and so on. Individual generated tests can then 
be viewed. 

## 15. Stress tests 

Run all 6 using `make stress`. Results from the [saved run](evals/results/stress/report.json):

| Test | | 
|---|---| 
| S1 | Correct spelling present in 88.9%, 98.3%, 98.9% of outputs, for memories of 24, 104, 367 terms respectively |
| S2 | No changes made to any of 4,000 sentences, with memory of 367 terms |
| S3 | 68 out of 69 tests pass, for apply_score thresholds of 0.50 and 0.55 (§12) |
| S4 | All 16 tests pass, covering a range of disfluencies, upper and lower case, punctuation and other variations |
| S5 | Times to load memory and rebuild index: 0.66, 2.97, 11.59 ms for memories of 24, 104, 367 terms |
| S6 | Correct spelling present in 82 out of 94 outputs |

4,000 sentences used for S2 are taken from Python docstrings. They were 
instrumental in identifying 2 bugs, namely changing "were" to WER and "is an"
to Ishaan. 500 of the sentences under test in §14.4 are also taken from this
corpus. It would be undesirable to include 4,000 in the denominator when
calculating success rates for the latter. 

Times reported as hits for S5 are for applying "Adith Narayanan" for all 3 personas. In
each case no application is made, so time measured (field p50_hit_ms) gives no
indication of time to make a successful application.

## 16. Unit tests 

160 tests in 6 files. Run using `make test`. 

| File name | No of tests | Area tested | 
|---|---|---| 
| test_fixture_integrity.py | 21 | Schemas; coverage of expected results; various configuration settings |
| test_engine.py | 40 | Calculation of confidence and decay; instructions; renames; deletions; suppression |
| test_robustness.py | 67 | Handling of various Indic scripts; phonetic matching; negative generated tests |
| test_api.py | 15 | Various API functions; application of scope; Unicode |
| test_live_path.py | 5 | Interfacing to formatter and HTTP, using stub |
| test_demo.py | 12 | Various functions and calls used in demo; start-up; JavaScript |

## 17. Results and effect of various options 

### How many more correct spellings would be applied using phonetics?

Using identical memory, thresholds and other options, switching on phonetic
matching increased the number of outputs matching the expected sentence
exactly from 17 to 418 out of 421. Both families below consist of 
mishearings not included in lists of variants for relevant lexemes.

| Family name | With phonetic retrieval | Without phonetic retrieval |
|---|---|---| 
| unseen_mishearing | 303/306 | 17/306 |
| indic_unseen | 115/115 | 0/115 |
| All families (tests passed) | 1,839/1,842 | 1,438/1,842 |

To run with phonetic matching switched on and off and generate corresponding
summary statistics:

``` 
make eval-generated 
.venv/bin/python -m psm.cli eval-generated --phonetics phonetics.null --out data/no-phonetics
``` 

Compare `by_family` in [the standard results](evals/results/generated/summary.json)
and `data/no-phonetics/summary.json`.

Individual words making up a multi-word name may of course
match known words. 

S6 measures the proportion of outputs containing the desired spelling, and
finds 82 out of 94, ie 87.2%. Of the remaining 12, 10 are unchanged, 1 has one
word only corrected, and 1 has incorrect case. These figures give little 
indication of the distribution of errors made by a recogniser.

### How many incorrect applications would be made? 

None, out of 32 tests expecting no application and 966 generated tests
expecting no application. Switching off only the common word guard resulted
in 7 incorrect applications in the 32 hand-written tests.

For the 69 hand-written application tests, with various options switched off:

| Options | Matching sentences / 69 | Tests passed / 69 | Unwanted edits / 32 |
|---|---|---|---| 
| Full set | 68 | 68 | 0 | 
| No co-occurrence | 67 | 66 | 0 | 
| No conflict handling | 68 | 66 | 0 | 
| No phonetic scoring | 67 | 65 | 0 | 
| No phonetics | 67 | 57 | 0 | 
| No common word guards | 58 | 52 | 7 | 
| Minimal set of policies | 58 | 41 | 6 | 

In each case, the first figure is the number matching expected sentence; the
second is the number passing all checks on expected application, reason,
suggestion, model-call budget; and the third is the number of
incorrect applications on tests expecting no edit.

With no phonetic matching, one fewer correction was made (A13-001) and one
fewer suggestion proposed (A13-002), and 9 fewer checks on reason passed. The 
last line shows the effect of restricting to suppression, verbatim,
already-canonical and exact match policies only. 

### Miscellaneous 

All 15 learning tests passed. No calls were made to the model. Median times
per input were 0.644 ms for the [hand-written tests](evals/results/baseline/summary.json)
and 0.258 ms for the generated tests. This covers `Engine.handle` only, excluding
recording results. Times will vary with machine speed.

--- 

# Part VI - things that went wrong 

## 18. Bugs identified 

The following 20 bugs were found during development.

| | Description of bug | How identified | Effect | 
|---|---|---|---| 
| 1 | Use of Soundex in building blocking index | Specification tests | Gate opened on every input sentence |
| 2 | Length used to determine dominant span, not confidence | Specification tests | Exact match rejected in favour of fuzzy match |
| 3 | Whole string compared to determine if new variant | Unit test | "Ship it on Tuesday" corrected to "Thursday" |
| 4 | Test for dormancy inside test for sufficient confidence | Specification tests | Well supported names not faded |
| 5 | Persona reference date read directly from input file | Writing this document | All names reported dormant at start |
| 6 | Various acronyms and common phrases unguarded | Stress tests | WER substituted for were in 20 out of 4,000 sentences |
| 7 | Various phonetic approximations, eg y→i, not handled by Metaphone | Stress tests | Only 36% of expected spellings applied |
| 8 | Regex `\w` does not match combining characters used in some Indic scripts | Extending to cover Indic | शर्मा tokenised as 2 words; 1 word output with combining character left over |
| 9 | 3 configured components not implemented | Checking against requirements | All results recorded as using index.sqlite_fts |
| 10 | Phonetic ablation switched off scoring only | Inspecting results | Results labelled as no phonetic matching |
| 11 | Confirmation of a name reduced overall confidence | Using demo | Seeded name confirmed as variant, reduced to proposed |
| 12 | 15 learning tests had no corresponding code to run | Checking against requirements | 6 behaviours specified, none implemented |
| 13 | Incomplete folding of y/i and p/ph/f | Inspecting breakdown of success rate by rule | Lower success rate for d→dh and s→sh than for the reverse changes |
| 14 | b↔v assumed peculiar to Bengali script | Inspecting breakdown by script | 8 out of remaining 9 Indic failures all 1 character difference |
| 15 | Errors in generated expectations | Running generated tests | 11 "incorrect" applications; 9 further failures due to incorrect expectation |
| 16 | Demo failed to create required tables on start-up | Starting demo on 'clean' machine | Page displayed correctly; all calls to API failed; message displayed that API unreachable |
| 17 | All names displayed as having changed on recording one correction | Using demo | Impossible to spot one name that had changed |
| 18 | Binding interpreted as licence to apply correction | Using demo | Name with known mishearing left uncorrected, as wrong window in focus |
| 19 | Race condition in self-healing code | Starting demo on 'clean' machine | One call failed; message that memory unreadable |
| 20 | --live, --replay options ignored | Running all commands listed | No calls made to live formatter; results recorded as live |

### 9 

index.sqlite_fts was specified as a component to build the index. It had not 
been implemented. All results were recorded as if it had been used. No test 
failed, because no test checked. 4 tests have now been added to check each
alias and that changing a setting has the desired effect.

### 10 

The original ablation switched off phonetic scoring only, leaving phonetic
retrieval in place. Results were labelled incorrectly. See §17.

### 11 

Names may be seeded with initial evidence already attached. There was no 
suitable place to store this, so it was used only while no other entries were
logged. Thus making one correction to such a name overwrote all previous
evidence with a single entry, and so reduced confidence. Making a further 
correction to confirm the name could reduce its state to proposed. Many tests 
would fail to detect this, since they start with a known state of memory and
make only one decision. 30 seconds clicking around in the demo was sufficient.

Lexeme now has a `prior` field. Migration 0002 adds the corresponding
`prior_alpha` and `prior_beta` columns. Confidence is calculated from the
decayed prior and logged observations. Beta(1,1) is used if there is no
prior information.

### 12 

No code existed to implement various behaviours specified for learning, so
corresponding tests could not be run. 6 behaviours were affected. All are now 
implemented, and corresponding tests run as part of `make eval`.

### 13 

Breaking down success rate by rule applied showed 100% success applying
sh→s and dh→d, but only 59% applying d→dh and 48% applying s→sh.
Investigation showed various holes, for example no folding of p, ph, f,
and y→i applied only after a consonant, so failed to correct Iyer or
Yashodhara. At that stage the success rate on generated tests increased
from 92.8% to 99.5%. The gate opened on 28.7% of the prose sentences,
compared with 43.4% before these changes.

### 14 

All failures on remaining Indic names were 1 character different, and occurred
in 4 of the scripts tested, ie Devanagari, Telugu, Odia, Malayalam. It transpired
that all alternate readings were generated assuming all occurrences of a
character were mis-recognised, so for example वैष्णवी gave alternative
reading baishnabii. This was clearly wrong where only one of 2 occurrences was
mis-recognised. Alternate readings are now generated for each combination.

### 15 

The generator assigned applications in rotation, ignoring bindings.
This led to 11 incorrect expectations in the known variant tests. Another
9 failures arose because the rule s→sh was applied to an existing sh,
giving, for example, Deshhpande.

### 16 

If there was no existing database, starting the demo gave an empty SQLite
database. The web page displayed correctly. Any call to /health, /memory, 
/dictate and so on failed, and the error message was displayed on the web page
as "API unreachable", "unreadable response". 

The first call made on starting the demo is to /health. It would seem 
desirable that this should create any required tables. `engine()` now does this
if no tables are found, and then seeds. An exception handler ensures a 
sensible message is returned in the response body, and this is displayed on
the web page. 

### 17 

If one name only was changed, the teach panel showed all 24 names as having
changed, most showing "0.833 → 0.833". 

The test was `abs(before - after) > 1e-9`. All names decay with time, so
the before and after values could differ even without a correction. The
comparison is now made to 3 decimal places, the number displayed.

### 18 

User dictated "ask shreyaaa menon to review the pull request". No change made, 
with 2 reasons for abstaining: 

``` 
ABSTAIN 'Shreyaaa Menon' unchanged, out_of_scope; matched Shreya Menon via observed_variant, 1.00
ABSTAIN 'Shreyaaa' unchanged, ambiguous_conflict; matched Shreyaa Bhattacharya via phonetic, 0.95
``` 

The first is clearly wrong, since the engine knew an exact form for the
mishearing. It should not have abstained on grounds of scope.

The second is more subtly wrong. It implies there was nothing to choose 
between the 2 names, whereas clearly Menon decides it. An explanation saying 
there is nothing to decide the issue, when in fact there is, is worse than
no explanation. 

The shorter span now gets `superseded_by_longer_span`. The full name
is corrected to Shreya Menon.

### 19 

The fix to bug 16 meant that on starting up with no existing database, the
first call to /health, and presumably other calls made simultaneously, would
both try to create the tables. One would fail, and return 503, and a header
would read "memory unreadable". 

The single-user demo can still receive simultaneous requests. A threading.Lock
has been added, with the double-check inside it, and a test added to make 4
simultaneous calls to /health and /memory with no existing database, and check that all 4
return 200. 

### 20 

Options --live and --replay were ignored. A call is now made to the 
appropriate formatter before running any tests, and if this fails an exception
is raised. All scored cases still use the formatted text from the fixture.
The initial call is excluded from the reported number of model calls.

## 19. Amendments made to test cases 

| Case | Amendment | Reason | 
|---|---|---| 
| A8-001, A8-003 | Change reason from standing_instruction to exact_observed_variant | Form applied was one of known variants. Instruction explains why form is known. | 
| B12-001 | Change reason to below_threshold | Gate opens; nothing retrieved worth applying |
| B14-001 | Ditto | | 
| B14-002 | Change reason to ambiguous_conflict | 2 names retrieved, neither applicable; abstain |
| B6-001, B6-002, B13-001 | Change reason to no_candidate | Phonetic codes different, so gate doesn't open. Better than abstaining. | 
| B10-001 | Change word under test | Original too distant to retrieve. New word retrieves, but abstains on grounds of dormancy. This is what test intended to test. | 
| A12-002 | Change to abstain | Original expected engine to apply correction to recogniser output, after formatter had discarded relevant words. Rewritten to test other half of problem, ie don't change correctly formatted name. |
| L5-001 | Change to activate, and rename class to cross_scope_activation | See below |
| B15-001 | Change reason to no_candidate | With wider folding, no keys in common with any name, so gate doesn't open. Strictly better. | 
| B7-002 | Change reason to single_observation | With wider folding, key matches "Shreya", so verdict PROPOSE. Text still unchanged. Cost of 1 suggestion. |
| Seed for a product | Remove various words as vetoes | Too specific. General rule is don't apply if common word and no supporting evidence. |
| Seed for an organisation | Add server | Guard referred to this form |
| Both Shreyas | Add shreya | Required to retrieve on first name only and so demonstrate conflict |
| A15-001 | Add new case | Person first corrected in Mail, dictated in Slack, mishearing known. Requires correction. See below. |
| scope_mismatch | Reduce to 3 cases, and add 66 new scope_carryover | See below |
| Seed for Shreya Menon | Add shreya menan | No person bound to just one app with known mishearing |
| Seed for Mayura | Add guard | "my aura" is an ordinary phrase |

### L5-001 

Originally expected state to remain PROPOSED if corrections made in 2 different
scopes. This was inconsistent with the view that a person who corrected a
colleague's name once in Slack and once in Mail had done so twice, so evidence
should accumulate independently of scope. State now changes to ACTIVE. Class 
renamed accordingly. Where a name applies is a separate question, tested by
B4-001. 

### scope_mismatch 

Originally expected no application if name applicable to an application, used
elsewhere. This is correct if the name is, for example, a channel, but not if
a person. There are now only 3 tests under this heading, and 66 new tests
under scope_carryover expecting application. Expectation is determined from 
type of name. 

### A15-001 

Person first corrected in Mail, dictated in Slack. Mishearing known, so
correction required. Written after engine failed to make correction. Flagged 
accordingly (§8.4, §18). 

## 20. Known limitations

A binding currently consists of just one fact. As noted in §8.4, an incorrect 
rule has been replaced by a more appropriate two-way classification, as
intrinsic or non-intrinsic, depending on the kind of lexeme. Clearly there is 
much more information available as to the number of applications in which a term
has been corrected, and whether there has been any user input regarding its
applicability. A term corrected in 4 applications would presumably be considered
global. 

As noted in A8-002, "ZDR" should be expanded to "Zero-data retention (ZDR)" at
its first occurrence in email. This is not done by the offline substitution.

The 3 generated cases with scores below 0.55 that should have been corrected
are: Mysuru 0.546, WER 0.462, Girish 0.540. So all would result in a spelling 
suggestion only, and no alteration to the input.

In S6, 10 terms were not corrected at all, 2 further terms failed to match the target
(case sensitive), 1 corrected only the first name, leaving the surname as
Krishnamurthi, and 1 capitalised vaani-gateway. 

A set of unit tests, using a stub in place of the various external systems,
tests much of the functionality of the formatter and associated HTTP adapters.
Nothing can be inferred from these as to the quality or extent of alterations
made to other parts of a sentence when formatting, or the benefit of including
further information in the model prompt. 

Each term has only one canonical spelling. A match between Devanagari
and Latin script does not result in a change.

Only the first 3 ambiguous letters in a span are varied when generating
alternative readings.

The synthetic mishearings tested against the system have been generated
from rules, based on information about ASR errors and on ISCII. There is no 
reason to suppose that these reflect the distribution of errors likely to be
made by any particular ASR.

There is no concept of user_id, and the demo uses 1 engine per process. This is
sufficient for an individual's memory. 

## 21. Decisions made 

### Fundamental 

D-001: Record individual observations. This allows re-calculation of degree of 
confidence with ageing of data. An additional projection is required on loading 
terms, and updating memory (§8.1). 

D-002: Each of a number of independent functions may contribute to the overall
decision. Each returns a score, rationale and reason
code. Benefits over a single function returning an overall score: ablations are
simply a list of functions to omit; any function may veto; and an audit trail is
automatically available. 

D-003: Apply information from memory, if available, when constructing the model
prompt. The offline tests use substitution alone. Some standing instructions,
such as expanding ZDR on first use in email, are not handled by this step.
The live formatter checks the proportion of tokens changed (§6).

D-004: Use Beta distribution. Alternative: count number of positive 
observations and apply a minimum threshold. Allows negative observations to be 
treated arithmetically; allows decay of confidence with age; and allows
calibration of returned confidence. Cost: 2 floats per term instead of 1
integer.

D-005: All interfaces to external systems to be via a Port, selected by
configuration string. Protocols in ports/, one or more Adapters in adapters/.
An ablation consists simply of a serialisable value to
include in output. 

D-006: Flag whether each fixture predates the engine. Check the proportion added later across
combined application and learning files (§14.2). 

D-007: Various areas not addressed: episodic and semantic memory; memory
associated with locations; other users' memories; influencing the output of the
ASR itself; expansion of macros triggered by key phrases. All seem inappropriate. 

D-008: 3 levels of scope: global, application, persona. Alternative: 4th level 
relating to location. No obvious additional class of error prevented by this.

D-012: Single user only. No user_id field. All tables and API assume only 1 user
and engine.

### Finding and vetting candidates 

D-015: Apply Romanisation folding prior to generating metaphones. Alternative: 
rely solely on metaphone. The various equivalences sh~s, th~t, aa~a, v~w, and
schwa at end of word, can all affect retrieval. In S6 the engine retrieved
the right term in 89 of 94 cases and corrected 82 (87.2%).

D-016: Automatically generate guards for common words, rather than
specify for each term. A user cannot reasonably be expected to do this. In 
addition, a common word must be an observed or declared form of the term
before it can be corrected, whatever its context. With 367 terms in memory,
the 4,000 prose sentences in S2 had no unwanted edits.

D-009: Two recent post-edits normally suffice to activate a new term.
A declaration or instruction can activate it in one observation (§12).

D-011: Action if decision is PROPOSE. No change made to input, but recorded 
separately with appropriate reason codes. A number of tests specifically expect 
PROPOSE, so would fail if collapsed into ABSTAIN. The demo lets the user
accept the suggested change.

D-025: If no action taken, return as reason code the most significant factor
preventing action. It may be undesirable to return merely that a single
observation prevented action, if, for example, script_fit also applied. A veto 
is a positive decision. 

### Testing 

D-022: Have 2 sets of application tests, of widely differing size. 69 hand-crafted and
1842 auto-generated. The former represent individual considered opinions as to
correct behaviour in each situation. Extending this set to, say, 3000 would be
pointless, as most would duplicate one of perhaps 12 opinions. The latter set 
are useful as a measure of performance, given known correct answers from the
method of generation. Results for each set reported separately. 

D-017: Provide 2 ablations of Phonetics. Simply omitting the scoring policy still
allows retrieval (65/69); using null phonetic encoder disables phonetic retrieval (57/69).
Initial version of results table quoted the former, incorrectly labelled. §18,
bug 10. 

D-014: No licence. All rights reserved, as stated in README.

### As a result of investigation 

D-010: Observations made in different scopes contributed independently towards
activating a term. Now all contribute. There seemed little justification for 
telling a user, for example, that they hadn't corrected a colleague's name twice,
once in each of 2 applications. Amended relevant test L5-001. 

D-018: Degree of confidence in a declared term should reflect prior knowledge.
There was no provision to store this, so confirming such a term reduced the
confidence! Store as Lexeme.prior; projection is now prior + log; add columns,
migration 0002. §18, bug 11. 

D-023: Apply Romanisation fold in reverse direction also. Discovered by 
examining failures by individual rule generating the mishearing. This increased the %
correct on the then-current derived tier to 99.5 (from 92.8), no additional false positives.
§18, bug 13. Only adverse effect is that B7-002 now proposes Shreya instead of
ignoring Shreyas. This is correct behaviour for this class of error.

D-024: b and v may alternate in all scripts containing both, not Bengali only.
§18, bug 14. Tamil excluded. 

D-026: A binding should only prevent correction where the scope is intrinsic. For example,
an out-of-scope binding prevented correction of a name with an exact recorded
mishearing, because some other application window had focus. Now only prevents 
where binding is intrinsic. Rationale and 3 relevant tests in §8.4. As this 
affects 69 tests, amended generator rather than individual tests.

### Unresolved 

D-019: At what point, if any, would it be beneficial to invoke the model
adjudicator? The relevant Port exists and the stub abstains; no calls made to
model during normal evaluation. The one hand-written application failure, A8-002, suggests
that it would be appropriate to call it when formatting, in accordance with a
standing instruction, rather than when deciding between alternative
candidates. Implementing this for this one test would distort all other results.

D-020: Store alternative canonical forms for each script? Currently the
engine vetoes a change between Devanagari and Latin scripts (B18).

D-021: Obtain list of common words from a suitable source. Current list in 
src/psm/data/common_words.txt is clearly only a stop-gap. Ideally obtain from 
ASR's vocabulary and LM. 

D-013: Mention that a dictation client was downloaded, unpacked and examined to determine
various aspects of its behaviour. No accounts accessed or created, no calls made
to any of its services, no alterations made or code copied. Relevant only to one 
aspect of taxonomy, namely per-application scope. Seemed proper to disclose this, 
and also state in README. 

## 22. Obtaining the results 

See [RUN.md](RUN.md). The following will re-create the various .json files of
results. Timestamps and timings will vary. For the additional comparison
with phonetic retrieval switched off, see §17.

```bash 
make install 
make test 
make eval 
make eval-generated 
make ablations 
make stress 
make explore 
```
