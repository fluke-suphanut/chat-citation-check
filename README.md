# chat-citation-check

> A small Python library for developers of chat-with-documents assistants that removes citations an LLM cannot back up and tells the user what it removed.

## Overview

chat-citation-check checks each page-and-line citation in an LLM answer against the lines your tools really returned to the model. It removes each citation that the record cannot back, and it tells the user what it removed.

## Objectives

A chat-with-documents assistant often answers with citations such as `[lease-0042 p.2 L5]`. Users trust a citation more than the sentence around it. A model can still cite:

- a document it only saw in a search result list
- a page it never opened
- a line next to the one it read
- a quote that is not on the cited line

Each of these looks sourced and is not. The fix is not a better prompt. Keep a record of what the tools returned, and check every citation against that record before the answer reaches the user.

## Key Features

- Records the exact lines each tool returned to the model in a `ReadLedger`.
- Checks that the cited document, page and every cited line are in the ledger.
- Checks that text in double quotes appears on the cited lines. Case, Unicode width, and extra spaces are ignored.
- Removes each failed citation and marks a sentence that lost all of its citations with `[unverified]`.
- Builds a short notice for the user that lists each removed citation and the reason.
- Can turn each kept citation into a Markdown link to a page viewer.
- Has no dependencies.

## Architecture

The library has two modules in `src/citation_check/`:

| Module | Contents |
|---|---|
| `ledger.py` | `ReadLedger`: records the lines a tool returned, per document and page. `record()` takes a line-number map; `record_page_text()` takes a text chunk and numbers its lines from `first_line`. |
| `check.py` | `check_answer()`, the result types `CheckResult`, `Citation` and `Dropped`, the `Reason` enum, and the `CITATION` pattern. |

The package exports `CheckResult`, `Citation`, `Dropped`, `Reason`, `ReadLedger` and `check_answer`.

## System Workflow

1. Each time a tool returns page text to the model, record those lines in a `ReadLedger`.
2. After the model answers, call `check_answer(answer, ledger)`.
3. For each citation, the checker confirms the document, the page, and every cited line are in the ledger. If the sentence quotes text in double quotes, the quote must appear on the cited lines. Case, Unicode width, and extra spaces are ignored.
4. The checker removes each failed citation. A sentence that loses all of its citations gets an `[unverified]` marker, so it no longer looks sourced.
5. `result.notice()` returns a short message for the user that lists each removed citation and the reason.

The citation format is `[<doc-id> p.<page> L<line>]` or `[<doc-id> p.<page> L<first>-<last>]`. A range may cover at most 40 lines.

The checker gives one of these reasons for each removed citation:

| `Reason` | Message |
|---|---|
| `UNKNOWN_DOCUMENT` | the assistant never read this document |
| `PAGE_NOT_READ` | the assistant never read this page |
| `LINES_NOT_READ` | the assistant never read these lines |
| `BAD_RANGE` | the line range is not valid |
| `QUOTE_NOT_FOUND` | the quoted words are not on the cited lines |

## Tech Stack

- Python 3.9 or later, standard library only
- setuptools for packaging
- pytest for the tests

## Quick Start

You need Python 3.9 or later. The library has no dependencies.

1. Run the demo from the repository root:

	```sh
	PYTHONPATH=src python3 examples/demo.py
	```

2. Run the tests:

	```sh
	python3 -m pip install pytest
	python3 -m pytest
	```

	If you use `uv`, run `uv run --no-project --with pytest python -m pytest` instead.

## Configuration

The library reads no environment variables. `check_answer()` takes two keyword options:

- `mark_unsupported` (default `True`): add the `[unverified]` marker to a sentence that lost all of its citations.
- `link_template` (default `None`): turn each kept citation into a Markdown link. It may use `{doc}`, `{page}`, `{start}` and `{end}`.

## Usage

The demo uses made-up documents in `examples/documents.py`. The scripted assistant reads all of page 2 of a lease and lines 1-2 of page 3. It then answers with six citations. Three of them are wrong on purpose.

```python
from citation_check import ReadLedger, check_answer

ledger = ReadLedger()
ledger.record("lease-0042", 2, {2: "The monthly rent is 15,000 baht, due on the 5th day of each month."})

result = check_answer(
	'Rent is "15,000 baht" [lease-0042 p.2 L2]. The deposit is kept [lease-0042 p.3 L3].',
	ledger,
)
print(result.text)
# Rent is "15,000 baht" [lease-0042 p.2 L2]. The deposit is kept [unverified].
print(result.notice())
# 1 citation removed because the source did not support it:
# - lease-0042 page 3, line 3: the assistant never read this page
# Sentences marked [unverified] have no remaining source. Check them before you rely on them.
```

To turn each kept citation into a link to the page viewer, pass `link_template="/docs/{doc}/pages/{page}#L{start}-L{end}"`.

## Project Structure

The main files and folders:

```text
src/citation_check/__init__.py   Public API
src/citation_check/ledger.py     ReadLedger
src/citation_check/check.py      check_answer and result types
examples/demo.py                 Scripted chat turn (no API key needed)
examples/documents.py            Made-up documents for the demo
tests/test_check.py              Unit tests for the checker and ledger
tests/test_demo.py               Runs the demo and checks its output
pyproject.toml                   Package metadata and pytest settings
```

## Testing & Evaluation

Run the tests with `python3 -m pytest` (see Quick Start). `pyproject.toml` sets the test path to `tests/` and adds `src/` to the Python path.

- `tests/test_check.py` covers kept and removed citations, each removal reason, ranges, quote matching, the `[unverified]` marker, link templates, the notice text and the ledger's input checks.
- `tests/test_demo.py` runs `examples/demo.py` and checks that it removes the three bad citations.

The repository has no CI configuration.

## Deployment

There is no deployment setup. The library runs inside your own application.

## Monitoring & Observability

The library does no logging. Use `CheckResult.ok`, `CheckResult.dropped` and `CheckResult.notice()` to see what the checker removed.

## Security

- The library makes no network calls and reads no secrets.
- `ReadLedger.record()` raises `ValueError` for a page or line number below 1.
- Recording the ledger is your job. If your tool layer records pages the model never received, the check passes when it should not.

## Troubleshooting

- **`ModuleNotFoundError: No module named 'citation_check'` when you run the demo:** run it from the repository root with `PYTHONPATH=src`.
- **A citation is not checked at all:** only the citation format above is recognised. Change `CITATION` in `src/citation_check/check.py` if your model uses a different format.
- **`ValueError: page numbers start at 1` or `line numbers start at 1`:** `ReadLedger.record()` numbers pages and lines from 1.

## Known Limitations

- The checker proves that a citation points at text the model saw. It does not prove that the text supports the claim. Pair it with an eval set that has known answers.
- Quote checks cover only text in double quotes. A paraphrase is not checked.
- Sentences are split on `.`, `!`, `?` followed by a space, and on line breaks. An abbreviation such as `No. 5` starts a new sentence.
- Only the citation format above is recognised. Change `CITATION` in `src/citation_check/check.py` if your model uses a different format.
- Recording the ledger is your job. If your tool layer records pages the model never received, the check passes when it should not.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

- This README and the docstrings in `src/citation_check/` are the documentation.
- Portfolio: https://suphanut.pages.dev

## License & Ownership

[MIT](LICENSE)

Maintained by fluke-suphanut.
