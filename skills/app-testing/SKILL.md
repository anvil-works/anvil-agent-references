---
name: app-testing
description: Write and run Pytest server tests with `anvil test` and verify Anvil app changes. Use after changes to server code behavior or database schema, when adding or fixing tests under `tests/server_tests`, or when testing HTTP endpoints or Uplink integrations. Does not apply to read-only code explanations or manifest metadata-only edits.
---

# App Testing

- **Server tests** (`anvil test`) runs tests for server logic and Data Table behavior.

Temporary environments and databases are used so the user's debug or production
databases aren't affected.

## Close the Loop

- Validate changed app files with `anvil --json validate <path>` (or `.` for
  changes spanning file types). Resolve validation or live-sync errors before
  running anything.
- For changed server behavior, decide whether a new test is needed. Don't force a test
  if it would be impractical. Prefer no new test over a bad test. Run `anvil test` as
  required to test the new behaviour.
- Report which tests you added or changed, the `anvil test` result, any bugs
  the tests found, any decisions you made about behavior the request didn't
  specify, and any other behavior exercised. If you added the Testing service,
  tell the user their tests now appear in the IDE's Tests sidebar. Distinguish static
  validation from runtime checks and identify anything still unverified. For UI changes,
  tell the user how they should test manually. If a command fails or is unavailable,
  report that limitation and complete the checks that remain possible.

Done when `anvil test` passes on the final synced commit if server behavior changed,
other available runtime checks pass, and the handoff identifies any blockers and
remaining manual UI checks. A successful syntax check alone is not runtime evidence,
and server tests do not establish that a Form's events or layout work.

## Server Tests

### Setup

Server tests live in `tests/server_tests/`, as pytest `test_*.py` files,
with shared fixtures in `conftest.py`.
`tests/server_tests/__init__.py` must exist; create it empty if it is missing.
Don't put any test files in the parent `tests/` folder.

The user can only see and run tests in the Anvil IDE when the app has the
Testing service. Before creating files under `tests/server_tests/`, ensure
`services` in `anvil.yaml` includes the Testing service:

```yaml
services:
- source: /runtime/services/anvil/tests.yml
```

`tests/server_tests/requirements.txt` must exist and should pin pytest to the
latest release from PyPI:

```sh
curl -s https://pypi.org/pypi/pytest/json | python3 -c 'import json,sys; print(json.load(sys.stdin)["info"]["version"])'
```

Add other test-only packages to this file, not to `server_code/requirements.txt`.

Tests need to run on Python 3.10 or later. If a run reports that Python is too old,
ask the user to upgrade the app's Python version in the IDE's Python Dependencies settings.

### Writing Tests

Import app code by the `package_name` in `anvil.yaml`:

```python
from MyApp.Orders import calculate_total

def test_total_includes_shipping():
    assert calculate_total(weight=2, region="Local") == 12
```

- Each run starts with an empty temporary database with the app's schema. Rows
  persist across tests in the same run.
- Use `anvil.users.force_login(user_row)` and `anvil.users.logout()` to test
  as a particular user, or as no user.
- Always use timezone-aware timestamps when appropriate. 
- To test an `@anvil.email.handle_message` function, call it with an
  `anvil.email.Message(...)` you construct.
- Server tests never send real email. To check the emails code sends,
  including from background tasks, use `anvil.testing.email.capture_emails()`.
- Background tasks run separately from the test, so mocks don't reach them. Call
  `anvil.testing.server.wait_for_background_tasks_to_finish()` before checking
  their effects.
- Server tests can only read App Secrets that have a test override or are marked
  **"Allow agents and tests to read this value"** in the IDE's App Secrets settings.

### Test Style

Aim for tests that assert expected behaviour and find bugs the developer
didn't consider, not tests that confirm the code you just wrote.
Before writing them, list the ways the behavior could plausibly be wrong.

Any client can call a server callable with any arguments, not just the ones
the Form sends. Consider unusual and invalid input, repeated calls, and rows
that are missing or belong to another user, with the wrong user or no user
logged in.

Try to test through real interfaces. Avoid implementation-coupled or
tautological tests. Test overall behaviour, not implementation details.

When a test fails, fix the code if it contradicts the request. If the request
doesn't say what should happen, choose the safest behavior and report the
decision. Never change an expected value just to match the code.

### Running Tests

`anvil test` runs the tests in the commit you have checked out, as synced to
Anvil. If `anvil test` warns about uncommitted changes, wait a few seconds for the sync to complete and rerun.

```sh
anvil test
anvil test tests/server_tests/test_orders.py
anvil test tests/server_tests/test_orders.py::test_refund
anvil test -k "refund and not slow"
anvil test --collect-only
```

Pytest's output streams to stderr.
