# Coverage Reader

Drop or paste a test coverage report and see what is worth testing next: files ranked by uncovered lines, the uncovered ranges, functions and branches in each file, a threshold check, a before and after comparison, and diff coverage for a pull request.

**Live:** https://thiraphat-ps-dev.github.io/coverage-reader/

One HTML file. No build step, no dependencies, no network requests. The report never leaves your browser.

## What it reads

- **lcov** (`lcov.info`), written by Vitest, Jest, c8, nyc, the Node test runner (`--test-reporter=lcov`) and most tools for other languages.
- **Istanbul JSON**: `coverage-final.json` (full detail) and `coverage-summary.json` (totals per file only).

Several files dropped together are merged into one report.

## What it shows

- **Totals.** Lines, functions and branches (and statements for Istanbul JSON) as covered/total and percent, with the counting rule stated. For lcov: a line is each `DA` record, a function each `FN` record with its hits from `FNDA`, a branch each `BRDA` record. A `BRDA` taken count of `-` means the block holding the branch never ran; it counts as not covered. The summary records (`LF`, `LH`, `FNF`, `FNH`, `BRF`, `BRH`) are not used, and a file where they disagree with the detail records is flagged.
- **Files ranked by what to test next.** Most uncovered lines first by default, because a file at 40% with 12 lines matters less than a file at 85% with 300 uncovered lines. Switch to uncovered branches, uncovered functions, lowest percent or path. A collapsible folder tree rolls the numbers up per folder.
- **One file in detail.** Uncovered line ranges (`7-8, 19-21`), functions never called with their lines, branches not taken by line (which block and branch, and whether it was evaluated or never reached), and hit counts. Add the source file and the lines are marked as executed, not executed, or executed with a branch not taken.
- **Threshold check.** Enter thresholds for all files and for each file and see pass or fail as a CI gate would, with the files that fail. A negative number is the most uncovered items allowed, as in Jest and Vitest.
- **Compare with a baseline.** Totals change, files that lost coverage, lines that were covered before and are not now, and new files with low coverage. Paths are matched even when the two reports were made in different folders.
- **Diff coverage.** Paste `git diff main...HEAD` and see what percent of the added and changed lines are covered, and which ones are not.
- **Worth knowing.** Files at 0%, functions never called, branches never evaluated, files that appear more than once (merged reports), and dependencies, build output, generated files or test files in the report with their effect on the total and a button to exclude them.
- **Export.** The ranked list as a Markdown table for an issue or a pull request comment.

## How it was checked

Real reports were generated with three tools, each of which also prints its own table of percentages and uncovered lines for the same run: the Node 26 test runner (`--test-reporter=lcov`), c8 12.0.0 (V8 coverage) and nyc 18.0.0 (Istanbul instrumentation, istanbul-lib-coverage 3.2.2, istanbul-reports 3.2.0). Small throwaway projects were written with functions that are never called, branches that are never taken, ignore comments, and a file no test loads.

- **Istanbul JSON, c8 and nyc.** Four runs (c8 and nyc, each with and without `--all`), each writing `coverage-final.json`, `coverage-summary.json`, `lcov.info` and the text table. For every file and for the total: statement, branch, function and line percent equal the text table; covered and total counts equal `coverage-summary.json`; the uncovered line list equals the table's "Uncovered Line #s"; and the lcov from the same run gives the same line hits, function and branch counts as the JSON. 164 comparisons, 164 equal, with no change needed in the reader.

- **lcov from the Node test runner.** Three real reports (6, 7 and 1 files): line, branch and function percent for every file and for the total, plus the uncovered line ranges of every file, equal Node's table exactly (82 comparisons, 82 equal). In every file the record counts also equal the `LF`/`LH`/`FNF`/`FNH`/`BRF`/`BRH` lines Node wrote.
- **Diff coverage.** A real `git diff` with a pure rename, a rename with edits, a new file, a deleted file, deleted lines and a new file no test loads was checked by hand: 41 added lines, 32 with coverage data, 21 covered (65.62%), the same lines the tool lists.
- **Compare.** The same run made from two different folders matches all 6 files through the path prefix with no change reported; the before and after reports of the change above give the totals Node printed for each.
- **Edge cases with answers worked out by hand:** an empty report, a file with no functions, a file with no branches, `BRDA` with `-`, the same file twice (in one text, in two files, and under Windows and POSIX spelling), CRLF line endings, summary records that disagree, a missing `end_of_record`, git diffs with quoted paths and with content lines that start with `---` and `+++`.
- **Size.** A generated report with 3,000 files (600,000 lines, 7.2 MB) parses in about 0.2 seconds and draws in under 0.05 seconds in Edge.
- **Hostile input.** Markup in paths, function names, branch fields, file names and diffs stays text.
- **Layout.** No element passes the right edge at 375px wide, including with very long paths.

### What real tools do that is easy to get wrong

- **Function names repeat.** Node writes `FN`/`FNDA` records with the same name several times in one file (two classes with an `area` method, anonymous functions in an array). A reader that keys functions by name undercounts: 6 instead of 10 in the test file. Here the nth `FNDA` for a name belongs to the nth `FN` with that name.
- **Rounding differs.** Istanbul based tools round percentages down, Node rounds to nearest. With 39,998 of 40,000 lines covered Node prints `100.00` and still fails a threshold of 100. The page has a switch for the two rules and compares thresholds the way each tool does.
- **Unloaded files are missing, not 0%.** A source file that no test imports does not appear in the report at all, so it does not lower the total. An empty file is left out too.
- **Node's branch records** are one per code block (`BRDA:line,block,0,count`), not pairs of if and else, and it never writes `-`. The page shows block and branch numbers as the report gives them.
- **Node and c8 count every line**, including blank lines and comments, while nyc counts lines on which a statement starts. For the same code and the same test run, c8 reported 85 of 116 lines and nyc 28 of 44.
- **c8 and nyc disagree on everything else too, and both are right by their own rules.** c8 writes one statement per line (statements always equal lines) and one branch per V8 code block, all of type `branch`; nyc writes real statements and one branch per path of each `if`, `?:`, `||`, `switch` case and default argument. Same run: branches 22 of 32 in c8, 20 of 31 in nyc. Numbers from the two tools cannot be compared with each other.
- **Ignore comments change the totals differently.** nyc drops an ignored function from the report (2 functions in the file), c8 keeps it and marks its lines as covered (3 functions).
- **`--all` lists unloaded files at 0%, but c8 cannot see inside them.** For a file with 2 functions that no test loads, c8 reports 1 function and 1 branch (the whole file as one block); nyc reports 2 functions and 2 branches.
- **Keys are absolute paths in the JSON and relative paths in the lcov** of the same run (`C:\...\src\math.js` and `src\math.js`). The page removes the common folder and matches the rest.

## Limits

- Vitest and Jest coverage output was not generated here. Both use the same Istanbul libraries as c8 and nyc to write these files, so they should read the same, but that was not run.
- Istanbul's `skip` flags and the optional `l` line map did not appear in any file c8 or nyc wrote, so they are not handled specially.
- The lcov 2 function records (`FN:start,end,name`, `FNL`, `FNA`) are read, but checked only against hand-written input: Node, c8 and nyc do not write them.
- Cobertura and Clover XML are not supported.
- Newly uncovered lines in a comparison are listed only when both reports instrument the same lines of the file. If the file was edited, line numbers no longer line up and only the counts are compared.
- Diff coverage trusts that the diff ends at the commit the report was made from. Changed files that are not in the report are listed but cannot be counted.
- A dropped source file is matched to a report file by name, so it is used only when one file in the report has that name. The button in the file detail assigns it directly.

## License

MIT
