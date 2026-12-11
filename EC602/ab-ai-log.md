# AI Usage Log

## AI Tool Used

I used ChatGPT, powered by OpenAI's GPT-6 model, as a research, technical guidance, debugging, and documentation assistant throughout my individual contribution to the EC602 pytest project.

My interactions with the AI were primarily conversational and iterative. Rather than asking it to generate an entire solution, I used it to understand unfamiliar parts of the pytest codebase, investigate concurrency behavior, reason about implementation details, develop additional test cases, troubleshoot errors, and validate my understanding of the project's technical decisions.

I estimate that approximately 70% of the effort was my own work and 30% involved AI assistance. This is a qualitative estimate rather than a measured division. I remained responsible for inspecting the repository, carrying out experiments, modifying and running tests, evaluating results, and deciding which findings were technically justified.

## How I Worked with AI

| Area | How I used ChatGPT | My contribution |
|---|---|---|
| Understanding #13693 | Asked for explanations of pytest's capture mechanisms, live logging, file-descriptor capture, and thread interactions. | Inspected the relevant source files and traced the implementation through `capture.py` and `logging.py`. |
| Understanding implementation details | Used AI to understand `CaptureManager`, `terminal_writes_uncaptured()`, `_WriteToOriginal`, and the live logging handler. | Examined the actual implementation and investigated how flushing, binary encoding, and attribute delegation worked. |
| Additional unit tests | Discussed possible edge cases and testing strategies for `_WriteToOriginal`. | Independently added three tests in `testing/test_capture.py` covering flush behavior, UTF-8 encoding, and attribute delegation. |
| Concurrent output testing | Used AI to reason about thread synchronization and deterministic regression-test design. | Developed the additional FD-routing regression test in `testing/logging/test_reporting.py`, using a custom pausing file wrapper and threading events. |
| Debugging | Asked for help understanding why an initial test setup did not exercise the intended file-descriptor routing path. | Investigated the stream configuration, corrected the setup, and verified the actual `_WriteToOriginal` path. |
| Further concurrency research | Discussed whether temporarily replacing `TerminalWriter._file` could introduce another shared-state race. | Conducted a controlled experiment involving concurrent writes and evaluated the result without treating it as a confirmed pytest defect. |
| Understanding #15237 | Asked for explanations of concurrent dictionary modification, snapshotting, and alternative synchronization strategies. | Examined `catching_logs.__enter__()`, the snapshot-based fix, and the corresponding regression test. |
| Testing and validation | Used AI to identify relevant test commands, interpret errors, and understand test results. | Ran the relevant pytest regression suites and Ruff checks and evaluated the results. |
| Documentation and presentation | Used AI to organize technical explanations and prepare my individual contribution statement and presentation. | Reviewed and corrected the material to ensure it accurately represented my work and the team's implementation. |

## Nature of the Collaboration

ChatGPT was particularly helpful in making unfamiliar parts of a large codebase easier to understand. I often approached it with specific source files, terminal output, test failures, or implementation questions. It then helped me break down the problem, identify relevant components, and determine what to investigate next.

The process was iterative: I would inspect the suggested code, run commands in my own environment, share the results, and continue investigating based on what actually happened. This was especially useful when developing the concurrent FD-routing test, where the initial test setup did not exercise the intended implementation path and required further debugging.

The AI therefore acted as a technical guide and debugging partner rather than an autonomous developer. The repository investigation, experiments, code modifications, test execution, and final technical judgments were carried out by me.

## Example of an AI Error

During the investigation of issue #13693, ChatGPT provided an inaccurate explanation concerning potential Windows console and Colorama compatibility implications of the live logging changes.

I questioned the explanation because the suggested compatibility concern had not been demonstrated through our testing. I revisited the implementation and considered the limitations of my testing environment, which was primarily WSL/Linux.

Since comprehensive Windows console testing had not been performed, I could not establish that the suggested behavior was a confirmed regression. I therefore treated it as an unverified compatibility consideration rather than an established defect.

Another instance occurred during the investigation of issue #15237, when AI-assisted research initially overlooked the related upstream pytest PR #15238. I independently examined the upstream project history and discovered that the PR had already been merged on November 28. I incorporated this information into my understanding of the issue.

These experiences reinforced that AI-generated explanations are not always complete or accurate. I used source-code inspection, controlled experiments, regression testing, and independent research to verify important technical claims before relying on them.
