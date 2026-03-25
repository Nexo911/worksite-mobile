# Browser startup notes

When the OpenClaw browser service starts (either via `openclaw browser` / `browser` tool or when the gateway auto-launches it), Windows logs repeatedly print:

```
ERROR: The system was unable to find the specified registry key or value.
```

This message comes from the Chromium subprocess probing optional registry entries (e.g., App Paths, policy keys) that simply are not present on some machines. It is benign.

To keep the browser tool happy and avoid additional credential complaints:

1. Enable the sandbox browser in config so OpenClaw can make predictable CDP launches:
   ```powershell
   openclaw config patch --raw "{\"agents\":{\"defaults\":{\"sandbox\":{\"browser\":{\"enabled\":true}}}}}"
   ```
   The gateway restarts automatically after this patch.

2. Use the same gateway auth token in the Control UI to avoid `token_mismatch` warnings.
3. If you still see the registry error, it can safely be ignored unless Chrome fails to launch.

I ran step (1) during this session so browser automation works, and this file records the fix for future reference.
