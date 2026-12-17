# Testing at Kyanite

How tests are written and run in the repositories of this organization. It is
for people and for LLM agents. Tests use the standard `testing` package. The
rules come from [lneto's TESTING.md](https://github.com/soypat/lneto/blob/main/docs/TESTING.md)
by Patricio Whittingslow, with our additions for firmware that runs on 32-bit
ARM, arm64 and riscv64 under [TamaGo](https://github.com/usbarmory/tamago).

The shared helpers are in
[`src.kyanite.computer/core/testkit`](https://github.com/kyanitecomputer/core/tree/main/testkit).
Import them from `_test.go` files only.

## Running the checks

CI runs the shared [Go workflow](.github/workflows/go.yml) with
`GOWORK=off`. Run the same steps before opening a pull request:

```sh
gofmt -l .                              # must print nothing
go fix -diff ./...                      # must print nothing
go vet ./...
GOARCH=386 go vet ./...
GOARCH=arm GOARM=5 go vet ./...
gostmt -allow .gostmt-allow ./...       # where enabled
commentcheck ./...                      # where enabled
golangci-lint run ./...                 # where enabled (v2; shared config: golangci.yml)
go test -race -shuffle=on ./...
GOARCH=386 go test -shuffle=on ./...    # 32-bit int and pointers
```

`gostmt` and `commentcheck` are small stdlib-only programs in [tools/](tools),
not a published module. Install them from a checkout of this repository:
`go install ./cmd/...` in `tools/`. CI builds them from the commit that the
workflow is pinned to.

Fuzz seed corpora run as part of `go test`. Builds for `GOOS=tamago` need the
TamaGo forks and run through each repository's Dagger module
(`dagger call ci`). Property tests live in their own module (see below) and
run with `go test ./...` inside it; the 386 run is off there.

## Where a test belongs

Test a behaviour at the lowest layer that shows it. A bug in a state machine
is tested against the state machine, not through the whole service.

| Layer | What is tested | Examples |
|---|---|---|
| Codec | Parsing and encoding of one message | FRU, PLDM, BER, slot records |
| State machine | Transitions, ordering rules, expected errors | `fsm`, power and slot machines |
| Service | Buffers, queues and policies around a state machine | sensors, console, store |
| System | Several services exchanging messages in memory | services over in-process NATS |

Put a test in the test file of its package and topic. Do not create a file per
test or per bug.

## Shape of a test

One table-driven test per behaviour, not one function per case. A row names
the case, gives the inputs and states the expected output and the expected
error, matched with `errors.Is`.

```go
func TestParseSlot(t *testing.T) {
	tests := []struct {
		name    string
		in      []byte
		want    Slot
		wantErr error // nil means success
	}{
		{name: "valid", in: []byte{0x01, 0x02}, want: Slot{ID: 1, State: 2}},
		{name: "empty", in: nil, wantErr: ErrShort},
		{name: "unknown state", in: []byte{0x01, 0xff}, wantErr: ErrState},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParseSlot(tt.in)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("err = %v, want %v", err, tt.wantErr)
			}
			if got != tt.want {
				t.Fatalf("got %+v, want %+v", got, tt.want)
			}
		})
	}
}
```

Anything with a sequence of exchanges is a table of steps: what is sent, the
state of each side afterwards and the expected error.

```go
steps := []struct {
	name      string
	event     Event
	wantState State
	wantErr   error
}{
	{name: "power on", event: PowerOn, wantState: Starting},
	{name: "late power on", event: PowerOn, wantState: Starting, wantErr: ErrBusy},
	{name: "ready", event: Ready, wantState: On},
}
for _, s := range steps {
	err := m.Handle(s.event)
	if !errors.Is(err, s.wantErr) || m.State() != s.wantState {
		t.Fatalf("%s: state %v, err %v; want %v, %v", s.name, m.State(), err, s.wantState, s.wantErr)
	}
}
```

Before adding a test function, check whether the case is a new row of an
existing table. Assert what the specification or the API documentation
prescribes, not incidental details of the current code.

## Regression tests

- Every fix comes with a test that fails without it. Check both: revert the
  fix and see the test fail.
- One bug, the smallest fix and one test. Two places with the same bug are two
  fixes.
- Fix a bug found by a test, a fuzzer or a new CI environment right away.
- When rewriting existing tests, introduce the bug each old test guards
  against and check that a new test fails too. When a fix changes what a test
  expects, say why in the commit message.
- A test that passes on any error proves little. Check which error you got,
  or what else shows the intended cause (a log line, a counter).

## Time and concurrency

Tests do not sleep, and their result does not depend on the wall clock.

- Code built on `time` is tested with `testing/synctest`, which runs it in
  fake time.
- A package that takes a clock as configuration (`func() time.Time`) gets a
  fake clock in tests that the test advances.
- Tests with goroutines hand control back and forth explicitly, with channels
  or `synctest.Wait`, instead of waiting for time to pass.
- A `select` on `time.After` may guard against a hang. It must not decide the
  result.
- A result must be the same under `-shuffle=on`, `-race`, any `-count` and
  with several test processes at once.
- Write files only under `t.TempDir()`, never into the source tree, and keep
  no state in package-level variables that one test leaves for the next.

## Speed

A unit test finishes in well under a second. A slow test is a bug to
investigate, not a timeout to raise: find out what it waits for. Run
`go test -v` and look at the times when a suite feels slow.

## 32-bit targets

- Run `GOARCH=386 go test ./...`. It finds wrong assumptions about `int` and
  pointer size.
- 64-bit atomics need 8-byte alignment on 32-bit platforms. Use the typed
  atomics (`atomic.Uint64`) and never `atomic.AddInt64` on a struct field.
- Builds for `GOOS=tamago` run in CI through Dagger. Host tests do not cover
  code behind tamago build tags, and host benchmarks do not predict a 32-bit
  ARM core.

## Test helpers and fixtures

- Helpers take `testing.TB` and call `t.Helper()` first.
- A helper that creates something registers its cleanup with `t.Cleanup`, so
  the caller cannot forget it. Cleanups run last in, first out.
- A helper that sets up a server fails the test with a clear message instead
  of returning an error. No global state in helpers.
- Share a helper when two packages need it. Put it in a helper package such as
  `core/testkit`, with its own table-driven tests, not in a copy per package.
- Inject `io.Reader`, `io.Writer` and clocks instead of faking globals.
- A fake embeds the interface and overrides only what the test uses, and has
  `var _ Iface = (*fake)(nil)` next to it.

### Test servers

- Start servers in process with no network listener. If a test needs a
  listener, bind `127.0.0.1:0` and use the address the system chose. Never use
  a fixed port.
- Turn off what the test does not need (websocket, monitoring, signals) and
  give the server short timeouts, so a stuck connection fails in seconds.
- Stop the server in `t.Cleanup` and wait until its goroutines have exited.
  Close clients first.
- `natstest.Start(t, natstest.Config{})` in `core/testkit/natstest` does all
  of this for the NATS server: no listener unless `TCP` is set, JetStream under
  `t.TempDir()`, short auth and write timeouts, optional auth callout, and the
  server log written to the test log when the test fails.

## Allocations

A hot path (frame handling, sensor polling, log fan-out) must not allocate
per call. Check it in a normal test, which also runs under `GOARCH=386`:

```go
var h Handler // fresh: a warm-up call hides first-use allocations
frame := validFrame()
if n := testing.AllocsPerRun(100, func() { _ = h.Handle(frame) }); n != 0 {
	t.Fatalf("Handle allocates %v times per call, want 0", n)
}
```

Allocation counts are the same on every architecture, so they are a better
gate than time per operation.

## Golden files

For large or binary output, compare with a file under `testdata/`.
`core/testkit/golden` reads `testdata/<name>.golden`, and `-update` rewrites
it:

```go
golden.CheckString(t, "door.mmd", machine.Mermaid())
// go test ./fsm -run TestExport -update    then review git diff
```

Review the diff of a golden file like code; never run `-update` to make a
failure go away. Store binary output as a hex dump so a diff is readable. To
test many inputs, put `testdata/<case>.input` next to the golden file and loop
over `filepath.Glob("testdata/*.input")` with one subtest per file.

## Fuzzing

Every function that parses untrusted bytes has a fuzz test written with
`testing.F`: network and bus protocols, file and metadata formats, handoff
structures, request bodies. A parser returns the parsed prefix and a typed
error on bad input. It never panics, loops forever or allocates without bound.

```go
func FuzzParseSlot(f *testing.F) {
	f.Add([]byte{0x01, 0x02}) // seeds: valid input, then every golden input
	f.Fuzz(func(t *testing.T, in []byte) {
		s, err := ParseSlot(in)
		if err != nil {
			return
		}
		if got, err := ParseSlot(s.Marshal()); err != nil || got != s {
			t.Fatalf("round trip of %+v gave %+v, %v", s, got, err)
		}
	})
}
```

Check in the seed corpus under `testdata/fuzz/FuzzParseSlot/`; `go test` runs
it on every build. When a fuzzer finds a failure, keep its file in the corpus
and add a row to the table test of the package. Long runs happen outside CI.
When a library implements the same format, compare with it as an oracle:
decode our output with that library and check that both agree. Do not let one
author write both the code and the oracle.

## Property and model tests

Hegel (`hegel.dev/go/hegel`) tests run the code against a simple model under
random sequences of operations, with shrinking. Hegel calls a Rust library and
runs on the host only, so these tests live in their own module, for example
`internal/proptest/go.mod`, and never enter a firmware build. Pin its version.
CI runs that module with the 386 step off. A failure becomes a table row in the
package it found the bug in.

## Benchmarks

Write them with `b.Loop`: do the setup before the loop, because `b.Loop` times
only its body and keeps the compiler from removing the calls. Report
allocations with `b.ReportAllocs`. Gate on
allocations with `testing.AllocsPerRun` in a test, not on ns/op: timings differ
between machines and across runs, and a CI gate on them either flakes or means
nothing. Vary the input size to see what the cost grows with, and compare two
runs with `benchstat`.

Coverage is information, not a gate, and does not replace regression tests.
