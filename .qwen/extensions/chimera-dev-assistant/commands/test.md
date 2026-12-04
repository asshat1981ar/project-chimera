# /chimera:test

Run the Project Chimera unit-test suite.

Execute: `cd "$(git rev-parse --show-toplevel)" && ./gradlew testMockDebugUnitTest --no-daemon`

If a specific module is being discussed, prefer `cd "$(git rev-parse --show-toplevel)" && ./gradlew :<module>:test` instead.
