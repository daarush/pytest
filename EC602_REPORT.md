# EC602 Report

By: Aarush Duvvuri, AJ Chiaravalloti, & Anshu Behera

## What We Did, and What is Left Undone

### #13693



### #15237

***Did*** - Fixed the missing capture glitch by changing the stream that the live log lines use to print. Instead of turning off capture, which broke outputs trying to go to `capsys` and `capfd`, the live log lines now use a copy of the original stream that is pointed to the terminal. This copy was already made by `pytest` before we tried fixing the glitch, so we are just reusing it.

***Undone*** - One thing we realized during research was that `pytest` should probably emit a warning when it changes the capture stream or when capture is suspended. We did not implement that, since it was unnecessary to fix the problem, but is a good idea for future development.

## Two Design Decisions: The Choices, Which We Made, and Why

### #13693



### #15237

1. *"Just Stop Suspending Capture"* - The original idea, which was the most obvious and simplest, was to stop suspending the capture. This lead to outputs heading to capture (`capsys` and `capfd`) no longer being lost, and our tests passing, since there was no longer a window for those outputs to escape via `print`. However, this also meant the live log lines disappeared, since those lines could not get passed the capture. This was particularly problematic because only one test failed, `test_live_logging_suspends_capture`, which just checks if the suspension happens. All other tests passed, despite live logging being completely broken. Once we realized this we added a new test, `test_live_logging_reaches_terminal_without_suspending_capture`, to explicitely check if the live logging appeared.

2. *"Write to the Saved Original Stream"* - When `pytest` makes the new capture stream it saves a copy of the original capture stream. This proved very useful, since for those live log lines that needed the original stream, we could just have them use the copy. That way, the outputs could still be captured by `pytest`'s special capture stream, live log lines can still appear by using the copy, and both can also happen at the same time.

## AI Logs & AI Tool Mistakes (and How We Found Out)



## Member Contributions

**Aarush** - 

**AJ** - Worked on the #15237 fix, including coding, testing, and summarizing the fix so that wider team (and others) could understand it. Also tested the team's #13693 fix and the #13693 fix adopted by the main branch. Confirmed the #15237 fix worked with both.

**Anshu** - 
