# EC602 Report

By: Aarush Duvvuri, AJ Chiaravalloti, & Anshu Behera

## What We Did, and What is Left Undone

### #13693

***Did*** - Fixed the lost-output bug by keeping capture on. Previously, writing a live log line turned capture off for the whole program, so output that other threads wrote at that moment went to the terminal instead of `capsys` or `capfd`. Now, in addition to capture staying on, only the live log line is sent to the terminal through a copy of the original file descriptor (`targetfd_save`, via `writeorg()`). This copy was already made by pytest when capture started, so we just reused it. We also added a test that checks if the live log line still appears on screen, since a simpler fix we tried of just not suspending capture (see below) made live logs disappear entirely without being detected by existing tests.

We added further test coverage around the implementation. Specifically, three unit tests for _WriteToOriginal, checking that the original stream is flushed before writing, that binary capture correctly encodes Unicode strings using UTF-8, and that file attributes are delegated to the original stream. Additionally, we added a concurrent-output test that exercises the actual file-descriptor routing path: while a live logging operation is paused, another thread writes to stderr, and the test verifies that this output remains captured. This supplements the existing tests by checking both the wrapper's individual behaviors and its interaction with concurrent output.

***Undone*** - Other features, such as `capsys.disabled()`, subtests, and the debugger, still turn capture off for the whole program, so the race can still happen there. A warning when capture is suspended from another thread (suggested on the main GitHub by the original issue author) was not implemented, but could be helpful. There are also some untested potential side effects that should be further investigated in the future. For example, a custom log formatter that prints would now have its prints captured. Furthermore, in the classic Windows console window, live logs may now show raw color codes, since pytest relies on colorama to display colors there and the live log text now skips it. Windows Terminal (such as the default on Windows 11) understands color codes on its own and is likely unaffected, but this is potentially a large problem, since the classic console window (which Windows 11 still includes) does not (by default) and pytest on Windows still wraps the console in colorama on all Windows versions. This was not realized until very late in the project since we tested only on Linux (WSL), and pytest does not use colorama on Linux or macOS.

### #15237

***Did*** - Fixed the crashing where setting up a log capture raised `RuntimeError: dictionary changed size during iteration`, as if another thread created a logger at the same moment. This is because `catching_logs.__enter__` loops over the entire Python's logger registry (`logging.root.manager.loggerDict`) to find loggers that do not propagate, so it can attach its capture handler to them. As it looped over the live registry, if another thread called `logging.getLogger()` during the loop, the registry grew and then crashed. It now loops over a snapshot, `list(loggerDict.values())`, so other threads can keep registering loggers without affecting the loop. Before writing the fix, we added a regression test, `test_catching_logs_tolerates_logger_registered_by_another_thread`, that makes the crash happen every time: a logger in the registry has a propagate property that, when pytest reads it in the middle of its loop, starts a second thread that registers a new logger and waits for it to finish. The test failed with the same error as the issue (at `logging.py:366`) before the fix and passed after it.

We also examined the regression test in detail to understand how it deterministically reproduces the concurrency issue. In particular, we analyzed how the custom logger's `propagate` property triggers a second thread to register a logger during registry iteration, ensuring that the test exercises the problematic timing rather than relying on nondeterministic thread scheduling.

*Note:* Upstream devs also merged the similar fix (PR #15238) on Nov 28; but according to the instructions given, we kept our own fix and our own test.

***Undone*** - Loggers that another thread creates after the snapshot is taken are not attached to the capture handler. This matches pytest's existing behavior (the code already notes that it misses loggers that become non-propagating after setup), but it is still a limitation. We did not test on free-threaded Python (3.13t/3.14t), where taking the snapshot itself may not be atomic, or on Windows or macOS.

## Two Design Decisions: The Choices, Which We Made, and Why

### #13693

We started with four choices:

1. Stop suspending capture (easiest)
2. Keep capture on and send only the live log text to the terminal through the original file descriptor that pytest saved (chose)
3. Add a lock so logging and printing take turns (heavy, and cannot control arbitrary prints in user code)
4. Only warn when capture is suspended from a separate thread (does not actually fix the problem)

We tried choice one but that failed. We then moved on to choice two which was successful. We never tried choice three or choice four. See below for more details:

1. *"Just Stop Suspending Capture"* - The original idea, which was the most obvious and simplest, was to stop suspending the capture. This led to outputs heading to capture (`capsys` and `capfd`) no longer being lost, and our regression test passing, since there was no window in which other threads' output could escape to the terminal. However, this also meant the live log lines disappeared under fd-level capture: in the default `--capture=fd` mode, with or without a fixture, and whenever a test used `capfd`. This was particularly problematic because the only existing test that we were using that failed was `test_live_logging_suspends_capture`, which just checks if the suspension happens. The other 56 tests we were using passed, despite live logging being broken in the default mode. Once we realized this we added a new test, `test_live_logging_reaches_terminal_without_suspending_capture`, to explicitly check if the live logging appeared. The previous test was renamed to `test_live_logging_does_not_suspend_capture` and was rewritten to check that capture is *not* suspended.

2. *"Write to the Saved Original Stream"* - When pytest starts fd-level capture, before redirecting fd 1 into its temporary file, it saves a copy of the original file descriptor, fd 1, which points to the terminal. This proved very useful, since for those live log lines that needed the original stream, we could just have them use the copy. That way, other outputs, including those from other threads, could still be captured by the capture's temporary file, live log lines can still appear by using the copy, and both can also happen at the same time. This is beneficial, because it reuses pieces pytest already had (`targetfd_save` and `writeorg()`), stays a small change, and does not touch the user's output.

3. *"Add a Lock & Make Logging and Printing Take Turns"* - This would have been heavier than the other choices and could not be enforced on an arbitrary `print` call in a user's code.

4. *"Just Add a Warning"* - While helpful, this would not fix the problem, and we only planned on using this as a last resort.

### #15237

For this issue, we had three choices:

1. Loop over a snapshot of the logger registry, made with `list()` (chose)
2. Hold the logging module's own lock during the loop
3. Catch the `RuntimeError` and retry the loop

We chose choice one.

1. *"Snapshot"* - Copying the registry's loggers into a list before looping is a one-line change, needs no lock, and changes no behavior that matters: loggers created after capture setup starts were never meant to be picked up by that capture (this is how #14375, the change that introduced the loop, describes it). The copy is shallow, so the list holds the same logger objects, and attaching the handler still affects the real loggers. It also matches what the issue author suggested.

2. *"Hold the Logging's Lock"* - This would be fully airtight, since no other thread could register a logger during the loop. However, the lock is private to Python's logging module and its API changed in Python 3.13, so pytest would depend on an internal detail. Holding it while pytest's code runs would also block every other thread's logging during setup and risk deadlocks.

3. *"Catch the Error and Retry"* - This hides the problem rather than fixing it, and a retry could fail again for the same reason.

## Additional Testing and Validation

As part of validating the implementation and our additional test coverage, we ran the relevant pytest regression suites covering logging reporting, logging fixtures, and output capture.

The logging reporting test file passed all 69 tests. The broader combined test run produced the following results:
- 236 passed
- 1 skipped
- 1 xfailed

We also ran Ruff checks on the modified test files to verify code quality and formatting. All checks passed.

These results provided additional confidence that the new tests worked alongside the existing logging and capture tests without introducing regressions in the areas covered by the test run.

The additional tests were developed on a separate contribution branch, keeping the work isolated for review before integration.

## AI Logs & AI Tool Mistakes (and How We Found Out)

- Claude assisted with writing the regression tests, fix, changelogs, and double checking the codebase for any bugs or major errors. However, we, as a team, independently validated the tests and fix. We also chose not to copy upstream's PR (mentioned above), and instead implemented our own solution.

- We also used the issue author's reproduction script and the contributor's `writeorg()` suggestion on #13693 threads.

- When asked about the side effects of the #13693 fix, AJ's session of Claude, Opus 5.5 High, said that the Windows color problem only affected old consoles where colorama was installed, and that Windows 10 and later handled color codes natively. However, further research on pytest and colorama showed that pytest actually uses colorama on Windows. When AJ asked it how the potential side effects could be tested, it re-read pytest's code and found that pytest requires colorama on all Windows installations. Furthermore, it found that the classic Windows console window, which is the default on Windows 10, does not handle color codes by default. This made the problem far more likely than originally thought (though still untested), but it was underestimated and ignored by us since we only used Linux (WSL), and the class uses Linux and macOS.

- While choosing the issues - Claude incorrectly reported that #15237 had no open PR, overlooking #15238, which was linked in the GitHub sidebar. We discovered this on November 15, disclosed it at the checkpoint, and continued with our independent implementation following with the professor's email.

## Member Contributions

**Aarush** - Reproduced both issues and wrote the failing regression tests for both, making them fail every time so the issue can be reproduced. Worked on the #15237 fix, including the code, testing, changelog entry, and documentation so that the rest of the team (and others) could understand it. Also forked the repository, set up the development environment, wrote setup instructions for the team, and ran the full test suite.

**AJ** - Worked on the #13693 fix, including coding, testing, and summarizing the fix so that wider team (and others) could understand it. Also tested the team's #15237 fix and the #15237 fix adopted by the main branch. Confirmed the #13693 fix worked with both.

**Anshu** - Focused on additional and more rigorous testing of the team's fixes, particularly around pytest's output-capture and live-logging behavior in #13693. Added three unit tests for _WriteToOriginal in testing/test_capture.py, covering flush ordering, UTF-8 encoding for binary capture, and delegation of file attributes to the original stream. Also added test_live_logging_preserves_other_thread_output_with_fd_routing in testing/logging/test_reporting.py to exercise the actual _WriteToOriginal file-descriptor routing path while another thread writes to stderr during live logging. This complemented existing concurrency tests by covering a more specific execution path.

Additionally, investigated the temporary replacement of TerminalWriter's underlying file during live logging and conducted a controlled experiment to examine potential concurrent writes through the same terminal writer. This revealed a possible shared-state race under the experimental setup, which was documented as an area for further investigation rather than treated as a confirmed production bug.

For #15237, examined the snapshot-based logger registry fix and analyzed the deterministic regression test to understand how it reproduces concurrent logger registration and verifies that iteration completes safely. Ran the relevant regression suites and Ruff checks to validate the added tests and check for regressions.
