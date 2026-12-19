# Running the demo 

From the top level of the tree: 

```bash 
make install 
make serve 
``` 

Point your browser at [this URL](http://127.0.0.1:8000). On the first hit, the 
database is created if needed and the demo loads 24 terms if memory is empty. You may wish to
run `make eval` from another window, or Ctrl-C out of the server process. All 
evaluation runs use only in-memory data structures, so there is no need to run
a server. 

You can view the results of previous runs directly, with no further
installation required, by opening [evals/results/explorer.html](evals/results/explorer.html) 
in your browser. 

## 1. Python, SQLite versions 

At least: 

| | Version | Command to check version | 
|-------------------|---------|----------------------------| 
| Python | 3.11 to 3.14 | `python3 --version` | 
| SQLite | 3.35 | `python3 -c "import sqlite3;print(sqlite3.sqlite_version)"` | 

SQLite is included with Python. 

`make install` will attempt to download and install all required Python
packages, and report which version of Python it is installing against. You 
can specify another Python with, for example, `make install PY=/path/to/python3.12`.
`make check-wheels` will then report the availability of pre-built wheels for
all supported versions of Python. 

## 2. .env file 

No special settings are required to run the standard demo and evaluations.
If desired, copy `.env.example` to `.env` and edit as appropriate, then restart
the server. Values set in the shell will override those in the file.

Some useful settings: 

| Name | Default | Description | 
|-------------------|---------|-------------| 
| SARVAM_API_KEY | | Key to access live service | 
| PSM_LLM | llm.stub | One of llm.stub, llm.sarvam, llm.cassette | 
| PSM_FORMATTER | formatter.passthrough | Set to formatter.llm to make use of LLM |
| PSM_STORE | store.sqlite | Set to store.memory if you don't want to persist |
| PSM_DATABASE_URL | sqlite:///./data/psm.db | Where to find the SQLite database | 
| PSM_INDEX | index.inmemory | Only built-in index |
| PSM_PHONETICS | phonetics.dmetaphone | Set to phonetics.null to disable | 
| PSM_POLICIES | see [src/psm/config.py](src/psm/config.py) | List of policies to apply, comma-separated |

## 3. Install all required packages 

    make install

This is equivalent to: 

    python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt && .venv/bin/pip install -e .

## 4. Set up database, apply migrations, insert seed data

To set up a fresh database and populate it with 24 names and other words
(see [evals/data/persona_seed.json](evals/data/persona_seed.json)): 

    make seed

This applies all outstanding migrations, and removes any existing data. If 
you only wish to apply migrations, leaving existing data intact:

    make migrate

## 5. Run the web server 

    make serve

This runs the FastAPI app, and serves the associated web UI and case browser,
all in the one process. The port can be overridden, for example: 

    PORT=8001 make serve

Transcripts are expected to be supplied as plain text, that is, recognition
will have been performed upstream. 

## 6. URL 

http://127.0.0.1:8000 (or other port, if specified) 

## 7. Actions to perform 

All references to `psm` refer to `.venv/bin/python -m psm.cli`.

| | Web UI | API | CLI | 
|-------------------|--------|-----|-----| 
| Supply one or more observations | edit field(s) in the result area, or use **dictionary** | POST to /observations | psm teach |
| View current state of memory | **memory**, or **dictionary** | GET /memory | psm inspect |
| Supply ASR output and corresponding formatted text | **dictate**: enter text in main box, and ASR output below | POST to /dictate | psm dictate |
| View result, showing changes made | result area; changes highlighted | return value | return value |
| View reasons why changes were or were not made | link under result | resolutions field in return value | written to stdout |
| Clear all memory and re-seed | **reset** | POST to /reset | make reset |
| View various sets of test cases | **evaluation** | GET /explorer | make explore |

### Example usage 

1. Click on **run it** next to "Adith Narayanan", and check that it changes
to "Aadith Narayanan". Click on the link to view further information as to
why this change was made. 
2. Run "My aura reading was completely off that day." and click
**without common_word_guard** to see "Mayura" substituted.
3. Run "Ask Rohit Venkataraman to check the build logs". Edit the resulting
text to change "Rohit" to "Rohith", then click **save my correction**. On re-running,
"Rohith" should be suggested; click **yes, write that**.
4. Click on **undo what memory did** to undo one or more actions. If 2 or more
are undone for a given term in the same app, that term will be suppressed for all applications.

If desired, you can perform similar actions via the CLI. Assuming a suitably
seeded database, for example: 

```bash
.venv/bin/python -m psm.cli inspect
.venv/bin/python -m psm.cli dictate "My aura translated the Hindi line incorrectly." \
--app com.tinyspeck.slackmacgap 
.venv/bin/python -m psm.cli dictate "My aura reading was completely off that day." --app com.microsoft.Outlook
.venv/bin/python -m psm.cli dictate "Ask Adith Narayanan why my aura translated the Hindi line incorrectly." \
--app com.tinyspeck.slackmacgap
```

Each `dictate` command will output the result and reasons.

## 8. Evaluations 

| Command | Description | 
|---------------|-------------| 
| make eval | Runs 69 application and 15 learning cases |
| make eval-generated | Runs 1,842 cases, reporting results broken down in various ways |
| make ablations | Runs 6 variants of the application and learning tests |
| make stress | Runs 6 further sets of tests, for example with various errors injected |
| make explore | Regenerates the case browser | 

Data files required for these are all checked into the repository. The generated
tests can be rebuilt using `make generate`. See also [Results and ablations](REPORT.md#17-results-and-effect-of-various-options)
for results obtained with phonetic retrieval turned off.

**Live connection check.** If a suitable API key is set,
then `make eval-live` will send one test request to check that the service is
available. If successful, it proceeds to run the normal application and
learning tests without sending further requests. The initial 'probe' is not
counted towards the reported number of calls. These tests give no indication
of the quality of live formatting.

## 9. Output files 

All under evals/results/: 

```text
explorer.html           as served at /explorer
baseline/
  summary.json          overall results, by class, reason code, etc.
  cases.jsonl           one record per case, including expected and actual texts,
                        reasons, memory contents, and full list of resolutions
  learning.jsonl        one record per case exercising the learning tier
  report.html           summary of results
generated/
  summary.json          overall results, broken down by various criteria
  cases.jsonl           one record per case
ablation-no-guards/     and similarly for 5 other sets of ablations
stress/report.json      summary results for the 6 sets of stress tests
```

Each of the above make targets will re-generate and overwrite the relevant
files, including dates and elapsed times. If you wish to retain results from 
a particular run, specify an appropriate label: 

    .venv/bin/python -m psm.cli eval --policies suppression,exact_variant --label my-ablation

## 10. Clear database 

    make reset

This removes all files under ./data, and re-seeds the database. The server 
should not be running. Alternatively, use the **reset** button on the web page
to clear and re-seed memory. 

## Tests 

    make test

See [The tests](REPORT.md#16-unit-tests). Many of the tests of formatting make
use of a simple HTTP server. If Node.js is installed, the demo tests also
run `node --check` on the JavaScript.

## Troubleshooting 

| Problem | Probable cause | Remedy | 
|----------|-----------------|--------| 
| No suitable version of Python 3.11 or later found | | specify path with PY= |
| No tables in database | migrations not yet applied | run make migrate, or make seed for a fresh demo |
| Port in use | | specify another port with PORT= |
| binaries under .venv/bin complain of no Python interpreter | .venv was created from a different directory tree location | rm -rf .venv and re-run make install |
| Package builds from source | no suitable wheel available for this version of Python and platform | check available wheels: make check-wheels |
| SARVAM_API_KEY ... not found | running make eval-live with no key set | run make eval instead, no key or network access required |
