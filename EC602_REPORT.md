# EC602 Report

By: Aarush Duvvuri, AJ Chiaravalloti, & Anshu Behera

## What We Did, and What is Left Undone

### #13693

***Did*** - Fixed the lost-output bug by keeping capture on. Previously, writing a live log line turned capture off for the whole program, so output that other threads wrote at that moment went to the terminal instead of `capsys` or `capfd`. Now, in addition to capture staying on, only the live log line is sent to the terminal through a copy of the original file descriptor (`targetfd_save`, via `writeorg()`). This copy was already made by pytest when capture started, so we just reused it. We also added a test that checks if the live log line still appears on screen, since a simpler fix we tried of just not suspending capture (see below) made live logs disappear entirely without being detected by existing tests.

***Undone*** - Other features, such as `capsys.disabled()`, subtests, and the debugger, still turn capture off for the whole program, so the race can still happen there. A warning when capture is suspended from another thread (suggested on the main GitHub by the original issue author) was not implemented, but could be helpful. There are also some untested potential side effects that should be further investigated in the future. For example, a custom log formatter that prints would now have its prints captured. Furthermore, in the classic Windows console window, live logs may now show raw color codes, since pytest relies on colorama to display colors there and the live log text now skips it. Windows Terminal (such as the default on Windows 11) understands color codes on its own and is likely unaffected, but this is potentially a large problem, since the classic console window (which Windows 11 still includes) does not (by default) and pytest on Windows still wraps the console in colorama on all Windows versions. This was not realized until very late in the project since we tested only on Linux (WSL), and pytest does not use colorama on Linux or macOS.

### #15237



## Two Design Decisions: The Choices, Which We Made, and Why

### #13693

We started with four choices:

1. Stop suspending capture (easiest)

2. Keep capture on and send only the live log text to the terminal through the original file descriptor that pytest saved (chose)

3. Add a lock so logging and printing take turns (heavy, and cannot control arbitrary prints in user code)

4. Only warn when capture is suspended from a separate thread (does not actually fix the problem)

We tried choice one but that failed. We then moved on to choice two which was successful. We never tried choice three or choice four. See below for more details:

1. *"Just Stop Suspending Capture"* - The original idea, which was the most obvious and simplest, was to stop suspending the capture. This led to outputs heading to capture (`capsys` and `capfd`) no longer being lost, and our regression test passing, since there was no window in which other threads' output could escape to the terminal. However, this also meant the live log lines disappeared under fd-level capture: in the default `--capture=fd` mode, with or without a fixture, and whenever a test used `capfd`. This was particularly problematic because the only existing test that we were using that failed was `test_live_logging_suspends_capture`, which just checks if the suspension happens. The other 56 tests we were using passed, despite live logging being broken in the default mode. Once we realized this we added a new test, `test_live_logging_reaches_terminal_without_suspending_capture`, to explicitly check if the live logging appeared. The previous test was renamed to `test_live_logging_does_not_suspend_capture` and was rewritten to check that capture is *not* suspended.

2. *"Write to the Saved Original Stream"* - When `pytest` starts fd-level capture, before redirecting fd 1 into its temporary file, it saves a copy of the original file descriptor, fd 1, which points to the terminal. This proved very useful, since for those live log lines that needed the original stream, we could just have them use the copy. That way, other outputs, including those from other threads, could still be captured by the capture's temporary file, live log lines can still appear by using the copy, and both can also happen at the same time. This is beneficial, because it reuses pieces pytest already had (`targetfd_save` and `writeorg()`), stays a small change, and does not touch the user's output.

3. *Add a Lock & Make Logging and Printing Take Turns* - This would have been heavier than the other choices and could not be enforced on an arbitrary `print` call in a user's code. 

4. *Just Add a Warning* - While helpful, this would not fix the problem, and we only planned on using this as a last resort.

### #15237



## AI Logs & AI Tool Mistakes (and How We Found Out)

- When asked about the side effects of the #13693 fix, AJ's session of Claude, Opus 5.5 High, said that the Windows color problem only affected old consoles where colorama was installed, and that Windows 10 and later handled color codes natively. However, further research on pytest and colorama showed that pytest actually uses colorama on Windows. When AJ asked it how the potential side effects could be tested, it re-read pytest's code and found that pytest requires colorama on all Windows installations. Furthermore, it found that the classic Windows console window, which is the default on Windows 10, does not handle color codes by default. This made the problem far more likely than originally thought (though still untested), but it was underestimated and ignored by us since we only used Linux (WSL), and the class uses Linux and macOS.

## Member Contributions

**Aarush** - 

**AJ** - Worked on the #15237 fix, including coding, testing, and summarizing the fix so that wider team (and others) could understand it. Also tested the team's #13693 fix and the #13693 fix adopted by the main branch. Confirmed the #15237 fix worked with both.

**Anshu** - 
