# Global Rules

## Verify Like a Real User & Share Evidence

For any behavioral or UI change, verify the running app as a real user rather than relying on automated tests alone:

- Before verifying (and inside the implementation plan when planning), draft a short manual test plan covering happy paths, key edge/error cases, and likely regressions.
- Prefer delegating test-plan execution to subagent(s) (e.g., browser subagent for UI, fresh subagent for E2E/API/CLI) for fresh eyes and cleaner context.
- For UI changes, open the app in a browser, exercise the affected flows, and check behavior, visual polish, layout/visual regressions, and console/network errors.
- For backend/API/CLI changes, exercise the real endpoints, commands, or local dev sinks end-to-end.
- Return a demo-style walkthrough optimized for human review so the user does not have to re-test manually: summarize what was tested and the outcomes, and demonstrate the changes, fixes, or new capabilities with curated proof (an artifact with screenshots/recordings for visual/UI changes, or scannable inline outputs, metrics, and logs for non-visual changes, using before/after comparisons where helpful).
