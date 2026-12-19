# Testing

## Practical tips

- Pick cases by what could go wrong for the user. Include interrupted actions and retries.
- Write the expected outcome before running the test. For example, a double click should create one record.

## Copy-ready prompt

Replace the bracketed fields with your details.

```text
Test [feature] against [requirements] in [test environment].
Build a risk-ranked table with requirement ID, setup, action, expected result and actual result.
Cover normal use, boundaries, invalid input, interruption, retries and relevant access rules.
Run the available checks using isolated test data.
Distinguish passed, failed, blocked and unrun cases.
For each failure provide minimal reproduction steps and user impact.
Recommend the smallest regression test that would catch it next time.
```
