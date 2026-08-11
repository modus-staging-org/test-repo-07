# Fix flaky test in the scheduler suite

Transient upstream 5xx responses now retry three times with exponential backoff and jitter.

Change #6 of 6 on branch `pr/20260811-121032-6-fix-flaky-test-in-the-scheduler-suite`.
