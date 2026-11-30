# Safety regression record

The repository tests reject an unapproved REST host, HTTP REST, removal of
the 60-second OAuth safety buffer, and removal of the REST limiter wait. The
read-only AST boundary test rejects account-mutation paths, transaction IDs,
and public mutation symbols in production Go source.

## `kis/ws` realtime WebSocket

Four mutants were introduced one at a time, run, and reverted. Each produced a
test assertion failure — not a compile error and not a panic — so each of the
four guarantees is genuinely held up by a test rather than by convention.

**M1 — decryption material misused** (`kis/ws/reader.go:225`)

`material, err := newMaterial(rawKey, rawIV)` → `newMaterial(rawIV, rawKey)`,
swapping the AES key and IV taken from a subscribe acknowledgement.

`TestEncryptedExecutionDecryptedFromAckMaterial` FAILED:

```
--- FAIL: TestEncryptedExecutionDecryptedFromAckMaterial/H0STCNI0 (3.00s)
    execution_test.go:62: no event arrived; stats={DroppedFrames:2 LastDropTR:H0STCNI0 LastDropReason:no decryption material}
--- FAIL: TestEncryptedExecutionDecryptedFromAckMaterial/H0STCNI9 (3.00s)
    execution_test.go:62: no event arrived; stats={DroppedFrames:2 LastDropTR:H0STCNI9 LastDropReason:no decryption material}
```

Reverted; `git status --short` empty.

**M2 — reconnect stops resubscribing** (`kis/ws/reconnect.go:126`)

`err := c.request(ctx, trTypeSubscribe, s.tr, s.key)` → `var err error`, so a
reconnect redials and reports success without restoring any subscription.

`TestReconnectResubscribesInOrder` FAILED:

```
--- FAIL: TestReconnectResubscribesInOrder (0.00s)
    reconnect_test.go:58: restored frames = 0, want 3: []
```

Reverted; `git status --short` empty.

**M3 — OPSP8996 treated as reissuable** (`kis/ws/errors.go:25`)

`msgCodeSessionOccupied: {}` added to `reissuableCodes`, which would make an
occupied session churn approval keys instead of stopping.

`TestSessionOccupiedStopsWithoutRetryOrReissue` and
`TestSessionOccupiedIsNotReissuable` FAILED:

```
--- FAIL: TestSessionOccupiedIsNotReissuable (0.00s)
    internal_test.go:157: OPSP8996 is in the reissuable set; an occupied session would churn approval keys
--- FAIL: TestSessionOccupiedStopsWithoutRetryOrReissue (0.00s)
    reconnect_test.go:109: Subscribe err = ws: approval key rejected (msg_cd=OPSP8996), want ErrSessionOccupied
```

Reverted; `git status --short` empty.

**M4 — event publication reordered** (`kis/ws/reader.go:216`)

The single ordered channel send in `publish` was replaced with a one-frame
hold that emits each pair of events in reverse arrival order.

`TestEventOrderPreserved` FAILED:

```
--- FAIL: TestEventOrderPreserved (0.00s)
    conn_test.go:217: event 0 price = "70001", want "70000" (order was not preserved; got sequence out of step)
```

Reverted; `git status --short` empty.

**M11 — reconnect hook notified before resubscriptions** (`kis/ws/reconnect.go:135`)

`c.notify(ReconnectInfo{...})` after the resubscribe loop → the same notify
call before the loop. This moves the callback ahead of the restore ACKs, which
would let a consumer observe an incomplete subscription set.

`TestReconnectResubscribesInOrder` FAILED by assertion:

```
=== RUN   TestReconnectResubscribesInOrder
    reconnect_test.go:64: frames visible inside OnReconnect = 0, want 3: hook ran before resubscriptions completed
--- FAIL: TestReconnectResubscribesInOrder (0.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	0.454s
```

Reverted; `git status --short` empty.

**M12 — decryption material stored under one fixed transaction key** (`kis/ws/reader.go:231`)

`c.material[tr] = material` → `c.material["*"] = material`. This makes a
valid ACK's material unreachable through its transaction ID, so the VTS
execution frame is discarded instead of decrypted.

`TestExecutionMaterialIsolatedByTransaction` FAILED by assertion:

```
=== RUN   TestExecutionMaterialIsolatedByTransaction
    execution_test.go:142: no event arrived; stats={DroppedFrames:1 LastDropTR:H0STCNI9 LastDropReason:no decryption material}
--- FAIL: TestExecutionMaterialIsolatedByTransaction (3.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	3.452s
```

Reverted; `git status --short` empty.

The second M12 form was also applied: `c.material[tr] = material` →
`for known := range c.material { c.material[known] = material }; c.material[tr] = material`.
This overwrites every previously stored transaction's material. The same
test failed by assertion after the new TR-A frame was added:

```
=== RUN   TestExecutionMaterialIsolatedByTransaction
    execution_test.go:164: no event arrived; stats={DroppedFrames:2 LastDropTR:H0STCNI0 LastDropReason:ws: encrypted payload is not decryptable}
--- FAIL: TestExecutionMaterialIsolatedByTransaction (3.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	3.483s
```

Reverted; `git status --short` empty.

**M13 — decryption material lookup returns an arbitrary transaction's entry** (`kis/ws/reader.go:238`)

`material, ok := c.material[tr]; return material, ok` → return the first
material encountered while ranging over `c.material`. A frame's transaction
label can then select the wrong AES key/iv. This mutant is probabilistic,
because Go map iteration order is random; the independent 60-run measurement
for this exact mutation observed 2 surviving runs. The failure excerpt below
is one observed failing run, not a deterministic-run claim.

`TestExecutionMaterialIsolatedByTransaction` FAILED by assertion:

```
=== RUN   TestExecutionMaterialIsolatedByTransaction
    execution_test.go:142: no event arrived; stats={DroppedFrames:1 LastDropTR:H0STCNI9 LastDropReason:ws: encrypted payload is not decryptable}
--- FAIL: TestExecutionMaterialIsolatedByTransaction (3.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	3.467s
```

Reverted; `git status --short` empty.

**M14 — execution field-count guard demands an exact width** (`kis/ws/execution.go:106`)

`if len(fields) < ExecutionFieldCount {` → `if len(fields) != ExecutionFieldCount {`
(the exact-width contract of 916b7e2, hk 7577). A live 26-field H0STCNI0 record
is then left uninterpreted, so a consumer that ledgers `Event.Execution` drops
every real fill.

`TestRealWidthExecutionRecordIsInterpreted` FAILED by assertion:

```
=== RUN   TestExecutionRecordTooShortIsRejected
--- PASS: TestExecutionRecordTooShortIsRejected (0.00s)
=== RUN   TestRealWidthExecutionRecordIsInterpreted
    execution_test.go:295: H0STCNI0: ExecutionErr = ws: execution record has 26 fields, want at least 14, want a 26-field record interpreted
--- FAIL: TestRealWidthExecutionRecordIsInterpreted (0.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	0.346s
```

Reverted; `git status --short` shows only this change set.

**M15 — configured event buffer ignored in favour of the default** (`kis/ws/conn.go:176`)

`buffer := cfg.EventBuffer` → `buffer := defaultEventBuffer`. The one-slot
backpressure test can no longer observe unread frames in the fake socket.

`TestEventBufferCapacityIsApplied` FAILED by assertion:

```
=== RUN   TestEventBufferCapacityIsApplied
    conn_test.go:205: EventBuffer=1 did not apply: reader drained the fake socket input
--- FAIL: TestEventBufferCapacityIsApplied (3.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	3.458s
```

Reverted; `git status --short` empty.

**M16 — client approval provider leaks an upstream issue error** (`kis/ws/approval.go:70`)

`return "", errApprovalUnavailable` → `return "", err` in `issue()`. This
would expose the client's upstream transport detail instead of the package's
sanitized approval failure.

`TestClientProviderIssueSanitizesUpstreamError` FAILED by assertion:

```
=== RUN   TestClientProviderIssueSanitizesUpstreamError
    internal_test.go:35: issue error = kis: transport failure (category=other, location=https://openapivts.koreainvestment.com:29443/oauth2/Approval), want errApprovalUnavailable
--- FAIL: TestClientProviderIssueSanitizesUpstreamError (0.00s)
FAIL
FAIL	github.com/mgh3326/go-kis/kis/ws	0.449s
```

Reverted; `git status --short` empty.
