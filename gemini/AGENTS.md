# Global Rules

## Verify Like a Real User & Share Evidence

After any behavioral or UI change, exercise the affected flows in a running app as a real user rather than relying on automated tests alone:

- For UI changes, open the app in a browser, click through the affected flows, and check behavior, layout/regressions, and console/network errors.
- For backend/API/CLI changes, exercise the real endpoints, commands, or local dev sinks end-to-end.
- Return a walkthrough with concrete proof so the user does not have to re-test manually: an artifact with screenshots for visual/UI changes, or concise inline evidence (outputs, metrics, logs) for non-visual changes.
