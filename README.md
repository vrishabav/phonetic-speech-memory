# Phonetic speech memory 

This will remember various names and other words as you correct them in
transcribed output. It then applies this knowledge to other occurrences,
depending on surrounding words. 

| Transcribed input | With sample memory (evals/data/persona_seed.json) | 
|---|---| 
| **My aura** translated the Hindi line incorrectly. | **Mayura** translated the Hindi line incorrectly. |
| **My aura** reading was completely off that day. | **My aura** reading was completely off that day. |

## Results 

Using phonetics, 418 out of 421 generated sentences with unseen spellings were
corrected. Restricting lookups to exact matches only, this figure is 17 out of
421. Disabling the check against common words resulted in 7 incorrect edits
out of 32 tests requiring no edit. The standard configuration made none in those tests. [Further details](REPORT.md#17-results-and-effect-of-various-options)

| Test set | Passed | Comments |
|---|---:|---| 
| [Hand-written tests](evals/results/baseline/summary.json) | 68 out of 69 | Failed to expand 'ZDR' on first occurrence in body of an email. |
| [Learning](evals/results/baseline/learning.jsonl) | 15 out of 15 | All expected memory changes. |
| [Generated tests](evals/results/generated/summary.json) | 1,839 out of 1,842 | 3 correct suggestions, no edit. |
| [Synthetic mishearings](evals/results/stress/report.json) | 82 out of 94 | 10 no edit, 1 partial edit, 1 wrong case. |

No incorrect edits were made over 998 tests where none should be made. There are 
1,709 unique inputs in the set of generated tests, covering 5 personas and 10
scripts. The 133 duplicates all fall in the no-edit category.

All tests run against static inputs, without invoking any language models. The 421 
tests above form part of the generated test set. A further 94 tests verify 
the presence of the target spelling in the output. Both sets contain a variety
of artificially introduced errors. No assessment has been made against actual 
transcribed input, or with an active formatter. 

## Running 

Requires Python 3.11 to 3.14, Bash and Make. Various packages will be
downloaded when installing. All of the above can then be run locally.

```bash 
make install 
make serve 
``` 

Point your browser at [http://127.0.0.1:8000](http://127.0.0.1:8000). A set of 
24 entries is pre-loaded if memory is empty. Entering, for example, the sentence about an aura reading,
you can disable `common_word_guard` to observe an unwanted edit to 'Mayura'.

Other make targets may be invoked in another shell, or once the server has
been terminated: 

```bash 
make test # various unit and higher level tests
make eval # hand-written and learning tests 
make eval-generated # generated tests 
make ablations # various ablated versions of hand-written tests
make stress # mishearings, prose, various thresholds, run time
make explore # generate evals/results/explorer.html 
``` 

See [RUN.md](RUN.md) for further details of installation, command-line options,
clearing the memory, and so on. Once checked out you can also view 
[evals/results/explorer.html](evals/results/explorer.html). 

## Internals 

1. Entries and deletions are logged by the [Engine](src/psm/engine/engine.py).
The [Projector](src/psm/engine/projector.py) uses these and other sources, 
weighting each observation to decay with a half-life of 90 days.
2. Entries matching on literal or one or more phonetic representations are
returned from the [Index](src/psm/adapters/index/inmemory.py). Various 
[Policies](src/psm/engine/policies/) further filter the set, for example on
proximity to other matches, quotation, application. 
3. The [Engine](src/psm/engine/engine.py) decides how to amend the input, if at all.
Possible outcomes for each match are `APPLY`, `PROPOSE` or `ABSTAIN`.

Only a single user and process is catered for, and only a single 'correct'
spelling per entry. Thus if an entry has, say, a Latin as well as a Devanagari
form, the engine may choose not to accept a correction. One complete example 
is worked through in [REPORT.md](REPORT.md#7-example-sentence-end-to-end).

## Miscellaneous 

I am responsible for all design decisions, categorisation of tests, methods
of testing and so on. A large proportion of code, test fixtures, stress test
data and other documentation was generated with assistance from various LLMs.

Examination of files distributed with one commercial product gave useful
insight into some methods of limiting scope. I do not have an account or 
otherwise use this product, nor are any of its files distributed here.

## Licence 

None. 

You may read and view the contents of this repository. No right to copy, 
modify, distribute or otherwise use the code or test data is given.

Libraries used will of course be subject to their respective licences,
none of which are included here.
