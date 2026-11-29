# Report the cleanup reason when the macOS lost-worker test times out (#378)

## What changed
The high-file-descriptor process-number test includes the job's recorded cleanup reason in its timeout. The test still waits for the child to exit and checks the expected reason.

## What was run
The November 29 scheduled macOS run on main reported one failure in this test. The November 28 run on the same commit passed. See the [native run comparison](https://github.com/Expectrail/Expectrail/issues/378#issuecomment-7262047423).

The historical fetch completed. All 19 focused LostWorkerTest cases passed on Linux. A Linux simulation through the test's process-number arm passed with the child stopped. With signals suppressed, the timeout reported that cleanup found one process and stopped zero. Full Linux discovery ran 6,126 tests with 57 skipped and exited 0. The export scan reported zero errors and warnings.

## Not done
The cause of the intermittent native timeout remains open. Native macOS has yet to run this diagnostic.

## Files
- `tests/test_orchestrator.py`
- This work log
