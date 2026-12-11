# refactoring instructions

 - reuse any code including but not limited to interfaces, classes, methods, utility methods instead of duplicating things.
 - whenver possible use the real things instead of creating mocks in the test.
 - look for any test utility methods including methods to create mocks.
 - catch any regression or new bugs.
 - remove any long running tests.
 - remove any redundant tests.
 - don't add flaky tests: no fixed timer ticks or timing races; run a new test several times to confirm it is stable.
 - never assert a value an async callback changes right after `await act(async () => {})` or another single flush; that
   is a timer tick in disguise. Wait on the outcome itself (`waitFor`, `findBy…`), settle the exact promise inside
   `act`, or give mocked queries `initialData` so nothing is loading. A bare flush is only acceptable before asserting
   that nothing changed, and even then prefer settling the promise, so the test proves the handler ran.
 - for each async test, name where each update happens: a promise handler that runs after the act scope closes renders
   through React's real scheduler, so its render must be waited for. Running a test several times locally doesn't
   prove it stable; CI timing differs.
 - look for any redundant react hooks.
 - see if there is any extra react rendering that could have been avoided.
 - check if a react hook is missing any dependency.
 - check for any stale cache.
 - cache data when computing it is expensive enough and the result could be reused.
