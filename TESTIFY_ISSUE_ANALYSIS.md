# Testify v1.11 Issue Analysis

## Problem Statement

After updating testify to v1.11 in PR #3439 (chore: update quic-go to v0.57.1), some tests started failing. The fix involved reordering operations in tests that use `require.EventuallyWithT`.

**Note**: This issue is NOT related to LogHarness. The failing tests were in `p2p/protocol/holepunch/holepunch_test.go` and `p2p/host/autorelay/autorelay_test.go`, which don't use LogHarness.

## Key Changes in PR #3439

Looking at the commit `f9685274`, the main changes were:

1. **p2p/protocol/holepunch/holepunch_test.go**: Reordered operations - moved `require.EventuallyWithT` call BEFORE `require.NoError(t, h1.Connect(...))`
   - Comment: "Apparently changing the order of the following two flakiness. https://github.com/libp2p/go-libp2p/issues/3440"

2. **p2p/host/autorelay/autorelay_test.go**: Changed from `require.Eventually` to `require.EventuallyWithT` with `assert.CollectT`

## Root Cause Hypothesis

### The Issue

The problem appears to be related to **timing and goroutine execution order** when using `require.EventuallyWithT` in testify v1.11.

### Why the Order Matters

1. **`require.EventuallyWithT` uses goroutines**: The function internally spawns goroutines that periodically check a condition
2. **Race condition with connection setup**: When `require.EventuallyWithT` runs AFTER a connection operation, the goroutines from `EventuallyWithT` might interfere with:
   - Network connection state
   - Protocol registration timing
   - Event ordering

3. **The fix**: By running `require.EventuallyWithT` BEFORE the connection operation, we ensure:
   - The condition check completes first
   - The connection operation happens after the protocol is ready
   - No race between the Eventually goroutine and connection setup

### Example from the Code

**Before (failing):**
```go
require.NoError(t, h1.Connect(context.Background(), peer.AddrInfo{
    ID:    h2.ID(),
    Addrs: h2.Addrs(),
}))
require.EventuallyWithT(t, func(c *assert.CollectT) {
    assert.Contains(c, h1.Mux().Protocols(), holepunch.Protocol)
}, time.Second, 100*time.Millisecond)
```

**After (fixed):**
```go
require.EventuallyWithT(t, func(c *assert.CollectT) {
    assert.Contains(c, h1.Mux().Protocols(), holepunch.Protocol)
}, time.Second, 100*time.Millisecond)
require.NoError(t, h1.Connect(context.Background(), peer.AddrInfo{
    ID:    h2.ID(),
    Addrs: h2.Addrs(),
}))
```

## Why This Started with Testify v1.11

Testify v1.11 introduced `require.EventuallyWithT` which:
- Uses `assert.CollectT` to collect assertion failures
- Runs condition checks in a separate goroutine/timing mechanism
- May have different timing characteristics than `require.Eventually`

The new implementation might:
- Have different goroutine scheduling
- Use different timing mechanisms
- Interact differently with test execution flow

## How to Reproduce

1. Use `require.EventuallyWithT` AFTER a connection/async operation
2. The Eventually goroutine might interfere with the operation's completion
3. Tests become flaky or fail intermittently

## Solution

**Always ensure `require.EventuallyWithT` runs BEFORE operations that depend on the condition being checked.**

This ensures:
- The condition is verified first
- Subsequent operations happen after the condition is met
- No race conditions between Eventually's goroutine and other operations

## Related Issues

- https://github.com/libp2p/go-libp2p/issues/3440
