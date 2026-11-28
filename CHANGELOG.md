# Changelog

All notable changes to smtp-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-27

- The README function that submits a message calls `quit` without a binding; the `!` after the call still passes a failure to the caller.  No signature of the package changed.

The manifest declares `host_only = true`: the package opens sockets and speaks TLS of the host, so a project at the embedded tier does not hold it.  No signature of the package changed.

## 0.1.0 — 2026-10-13

The implementation of the interface published as 0.0.1 through 0.0.4.
Every `todo()` body is gone: the signature and the effect row above each
function are the ones that were reviewed, and what changed is that each
one now does what it says.

### Added

- **Every body.**  The 87 functions declared with `todo()` bodies have
  real ones — the command and reply codec, the three authentication
  mechanisms, the message builder, the two transports, and the session
  functions over `SmtpTransport`.  All 68 public functions answer.
- **`tests/smtp_edge_tests.nv`**, 44 tests over the four rules an SMTP
  client gets wrong: dot-stuffing (a body line that is a single dot and
  one that begins with a dot), the CRLF the wire needs whatever the
  caller's body used, the continuation character that makes a capability
  list one reply, and the first digit that makes a 4xx temporary where a
  5xx is permanent.  Four of the tests run a whole submission over a
  loopback socket, which is the only way `SmtpTcp`'s own bodies, the
  ten-minute DATA budget and the pipelined-envelope drain are reached.
- **`tests/smtp_api_tests.nv`**, 46 tests over the interface a caller
  actually meets: the session's states and the words a refusal names
  them with, EHLO sent twice and STARTTLS refused where a transaction is
  in the way, the reply a `354` is followed by, RSET's events, every
  authentication exchange against a transport whose encryption is the
  question, the envelope's pipelined and sequential paths, the reply
  code's class, and two tests over a real loopback socket — a peer's
  reset read as a broken connection, and `starttls` driven from a socket
  into the standard library's missing handshake.

### Changed

- **`MAIL FROM` and `RCPT TO` are pinned against the colon.**
  `smtpwire.encode` rendered `MAIL FROM: <addr>`, with a space after the
  colon, and RFC 5321 § 3.3 says in as many words that "spaces are not
  permitted on either side of the colon following FROM in the MAIL
  command or TO in the RCPT command".  The address now goes through
  `frame_path`, which joins it tight and spaces only the ESMTP parameter
  after it; an address carrying a CRLF is refused exactly as before.
- **A message body that is not 7-bit text says so at the top.**  The
  renderer writes a root body that carries a NUL, a lone CR or a line
  past the soft limit as base64 — and it was writing those bytes with no
  `Content-Transfer-Encoding` header, so a reader showed the base64
  instead of the message.  `root_encoding` now answers what the root's
  bytes are, and the header is written only when there is one to write:
  a `7bit` body gets none (a reader assumes it) and a multipart gets
  none either, which RFC 2045 § 6 requires — a group is not encoded, the
  parts inside it say what they are.
- **An encoded word ends on a character boundary.**  The walk that
  decides where a long non-ASCII header value is cut was inspecting the
  byte before the cut rather than the one at it, so a cut could land
  inside a three-byte character: the word ended with a broken sequence
  some readers show as a replacement character and the word after it
  began with a continuation byte that decodes to nothing.
  `encoded_words` now moves the whole character into the next word;
  `tests/smtp_api_tests.nv` pins a 43-byte prefix followed by `€` at
  byte 45, which is exactly that cut.
- **Boolean comparisons read `not`.**  `novo.lint`'s `redundant-bool`
  reported 26 `x == false` sites in `tests/smtp_api_tests.nv`, every one
  of them an assertion about something that is *not* the case, and all
  26 now read `test.assert(not …)`.  Neither suite this release
  inherits had a site, at `HEAD` or now.

### Requires

- **`novo = ">= 0.20.2"`**, up from `>= 0.9.1`.  The old floor was raised
  for the interface release so that a signature could name `TlsConfig`,
  and an interface proves only that a signature type-checks.  Every body
  here was compiled, run and measured with 0.20.2.

### Known

- **STARTTLS cannot complete against a real server.**  `std.tls` has no
  client handshake over an already-open socket, which is what STARTTLS
  is, so `smtptrans.SmtpTls.smtp_upgrade` answers `IoOther` naming the
  filing
  (`bugs/stdlib/tls-has-no-client-handshake-over-an-already-open-socket`).
  Everything around it works and is tested over `SmtpTape`, whose
  `smtp_upgrade` answers a `SmtpTls` copy: the `220` handling, the
  injection defence that refuses bytes a server spoke after its `220`,
  and the capability list emptied by the upgrade.
- **The `now_ms` argument every step takes is not consulted.**  A step's
  effect row is its transport's, so no body of a step can read a clock.
  What a session enforces is the budget the options declare, and what
  fires it is the socket's own receive deadline, which the caller sets
  from the same two numbers; `Err(IoTimedOut)` from a transport becomes
  `SmtpTimedOut(command, budget)`.  `smtpsend.now_ms` is the reading a
  later field would use, and it is the package's only `[time]` row.
- **`SmtpUpgraded` is never in an event list.**  `SmtpUpgrade` carries
  the upgraded session and the transport that replaced the old one, and
  no events: the state and the emptied capability list already say what
  happened.
- **No step answers a session in `SmtpSendingData`.**  `send_data` goes
  from `SmtpInTransaction` to `SmtpReady` in one call, and the variant
  is declared for a state machine that would report progress through a
  body long enough to be worth reporting.  A caller can still build a
  session in it by hand — `tests/smtp_api_tests.nv` does, to pin the
  word a refusal names that state with — but nothing the package
  answers returns one.
- **`SmtpNoRecipientAccepted` does not carry the refusals.**  They stay
  on the session it closed, where `refused_of` reads them; an error
  carrying its own copy would be a second source for one answer.
- **`require_tls` guards AUTH and not the envelope.**  A session with
  the default options refuses to authenticate over a cleartext
  connection, and `send_envelope` and `send_data` do not consult it:
  what travels there is the message, and the policy decision that
  governs it is `allow_cleartext`'s.
- **A non-empty `SmtpNoSafeMechanism` needs the options built by
  hand.**  It is answered when a server offered mechanisms and none of
  them is safe without TLS.  A session that requires TLS refuses at
  `require_encryption` before the choice is made, and `allow_cleartext`
  clears `require_tls` and `require_safe_auth` in the same call — so
  the public constructors cannot produce it.  A caller that writes
  `SmtpSessionOptions` field by field can, and does: `require_tls` off
  with `require_safe_auth` still on is the one combination that asks
  for a cleartext password and then refuses to send one, which is what
  the variant is for.  `tests/smtp_api_tests.nv` reaches it both ways —
  through `authenticate`'s preference order and through
  `authenticate_with`'s own check — and the empty case, a server with
  no AUTH line at all, is a third.

### Design notes

- **The body is read as lines, in this order: normalise, stuff,
  complete.**  The endings become CRLF first, then a dot at the start of
  a line is doubled, then the terminating line is appended.  The order
  is what makes a dot after a bare LF a line's first byte; an
  implementation that looked for CRLF-dot would let that dot through and
  the server would end the message there.
- **The pipelined group is `MAIL FROM` and every `RCPT TO`, and nothing
  else.**  `DATA` is a barrier — RFC 2920's own rule — so the `354` is
  read by `send_data` and never by the envelope, and the body cannot
  have gone out before the server agreed to receive it.
- **The load-bearing rules were mutation-tested, and each one is
  pinned.**  Ten deliberate breaks, run one at a time under
  `novo test --isolate` with the source restored byte for byte after
  each: a dot at the start of a line not doubled; a bare LF never
  completed; a CRLF already present doubled; the continuation character
  in column four never continuing a reply; `class_of`'s 4xx and 5xx
  swapped; the STARTTLS injection byte count removed; the address
  joined to `MAIL FROM` with a space; the reply after the final dot
  read on the command budget instead of the ten-minute one; the
  encoded-word cut back to the pre-fix walk; the root
  `Content-Transfer-Encoding` line dropped.  All ten turned a suite red
  and no mutant survived — so the two fixes under `Changed` are pinned
  by the suites that found them.

This release requires novo 0.23.0 or later.

## 0.0.5 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.4 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- mime-nv: `^0.0.1` to `^0.1.0`.
- base64-nv: `^0.0.1` to `^0.1.1`.
- calendar-nv: `^0.0.2` to `^0.2.0`.

## 0.0.3 — 2026-09-18

### Changed

- **`smtptrans.dial_tls` and `.tls_for` name `TlsConfig`**, the standard
  library's own record, and `SmtpTlsConfig` is gone.  `std.tls` became
  reachable from user source on 2026-09-18: `use std.tls` resolves, the
  surface is spelled `tls.*`, and `docs/stdlib/tls.md` is its page.  The
  reason this package declared its own record — no `use` brought the
  module into scope, so no signature could name its type — no longer
  holds, and the globally-unique type rule prefers one record over a
  prefixed clone per package.
- **Nothing was dropped.**  `SmtpTlsConfig`'s three fields — `hostname`,
  `verify_peer`, `ca_bundle_path` — are three of `TlsConfig`'s five,
  field for field.  The other two, `cert_path` and `key_path`, are the
  server side's PEM paths, which a submission client leaves empty.
- **`smtp_upgrade` is unchanged.**  It still takes a hostname and no
  options: STARTTLS happens inside a conversation that is already open,
  and there is no second set of options to apply to a socket the caller
  already handed over.
- **`tls_for` stays and is now exactly `tls.config_for_client`.**  It is
  kept so an implicit-TLS dial needs one `use`, not two.

### Requires

- **`novo = ">= 0.9.1"`**, up from `>= 0.8.9`.  The package names
  `TlsConfig`, which the 0.9.0 toolchain has no module for: `std.tls`
  ships as a reachable module in 0.9.1.  A 0.9.0 build of this release
  fails on the undefined type, so the floor states it rather than
  letting it be discovered at `E2033`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md).

### Changed

- **`smtptrans.dial_tls` and `.tls_for` name `SmtpTlsConfig`**, a struct
  this package declares, where 0.0.1 named a bare `TlsConfig`.  No such
  type exists in any build: the standard library's TLS surface is not
  published, and the name type-checked in 0.0.1 only because the
  undefined-type check (`E2033`) had not landed.  The fields are the
  ones the two functions always meant — `hostname` for SNI and the
  certificate name match, `verify_peer`, and `ca_bundle_path` for a
  caller that pins its own roots.  `smtp_upgrade` is unchanged: it takes
  a hostname, because STARTTLS has no second set of options to apply.
  A 0.0.1 consumer could not have called either function, so nothing
  that compiled before stops.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `smtpwire` — the command and reply codec, sans-IO and `[]`
  throughout: commands as values, multiline replies as one reply,
  the enhanced status code beside the three digits, the capability
  list, dot-stuffing with its terminator, and the pipelining rule.
- `smtpsend` — the session: the greeting, EHLO, STARTTLS with the
  discard that is this package's load-bearing rule, AUTH, the
  envelope with a refused recipient as an event rather than an error,
  DATA with its own ten-minute budget, RSET and QUIT.
- `smtptrans` — `SmtpTransport[e]` with `smtp_upgrade`, the method no
  other transport in this cohort has, and `SmtpTcp` / `SmtpTls`.
- `smtpauth` — PLAIN, LOGIN and CRAM-MD5 as functions from a challenge
  to a response, with `best_mechanism` preferring PLAIN on TLS and
  CRAM-MD5 without it, and refusing everything else on a cleartext
  connection.
- `smtpmsg` — the RFC 5322 builder: the envelope kept apart from the
  headers, `with_bcc` that touches no header, MIME multipart bodies
  over mime-nv, base64 attachments, RFC 2047 encoded words, and
  `header_fault`, the injection check `render` calls.

### Known

- **Everything the server said before STARTTLS is discarded**, and
  that is the load-bearing rule.  The pre-upgrade capability list is
  the attacker's if there was one; `starttls` resets it, requires a
  second EHLO, and there is no accessor for the earlier list.
- **The read buffer is discarded too.**  A server that sent anything
  between its `220` and the handshake gets
  `SmtpPipelinedAfterStartTls` rather than having those bytes obeyed
  as replies inside the TLS session — CVE-2011-0411's class.
- **STARTTLS is a transport that replaces itself**, which is why the
  trait has `smtp_upgrade` and why it answers a new transport rather
  than mutating one.
- **The envelope is not the headers.**  A blind recipient is in the
  envelope and in no header; `with_bcc` is the function whose whole
  purpose is that it touches none.
- **The date and the message identifier are fields**, so a rendered
  message is byte-for-byte reproducible.
- **Injection is refused in the encoder, twice**: a newline in a header
  value and a control character in a command argument.
- **A refused recipient is a value.**  Twelve recipients with one bad
  address is eleven deliveries and one report.
- **No `smtp-codec-nv` row yet.**  `smtpwire` is sans-IO and lifts out
  unchanged if a second consumer — a server, a milter, a proxy —
  appears; the README argues why symmetry alone does not earn it.
- **DKIM is a missing row** nothing on the grid names: a
  canonicalisation, a hash and a signature over selected headers,
  belonging in its own `core` package that `smtpmsg` would depend on.
- **Four `core` dependencies**: mime-nv, base64-nv, crypto-nv and
  calendar-nv.
- **No device claim.**  The package is `host`.

### Design notes

- **Why there is no `smtp-codec-nv`.**  `smtpwire` is the whole codec:
  a line, a three-digit number, a continuation character in column
  four, and dot-stuffing.  The three codec packages this cohort sits
  over each exist for a reason SMTP does not have.  mqtt-codec-nv
  exists because a device runs the codec and not the client.
  websocket-codec-nv exists because the framing is intricate — masking,
  fragmentation, sixteen close codes — and because a server, a proxy
  and a fuzzer all want it without a socket.  grpc-codec-nv exists
  because the call state machine is the protocol.  No device speaks
  SMTP, the framing is a line, and the state machine is nine states of
  "did the server say 2yz".  A second consumer that wants the codec and
  not the session — a server, a milter, a proxy that rewrites
  envelopes — is what would change it, and `smtpwire` is sans-IO
  already, so it would lift out unchanged.
- **Why `layer = "host"` rather than `layer = "core"` with
  `host_modules`.**  The narrower layer with the wider modules named is
  the shape for a package whose subject is the pure half.  This
  package's subject is submitting a message over a socket, and the
  codec is there because a session needs one.
- **The effect rows, module by module.**  `smtpwire`, `smtpauth` and
  `smtpmsg` are `[]` throughout.  `smtptrans.dial_tcp` is `[io, net]`,
  which is `std.net`'s own row, and `smtptrans.dial_tls` is `[net]`,
  which is `std.tls`'s and is narrower.  `smtpsend.now_ms` is `[time]`
  and is the one function in the package that reads a clock.  Every
  session function in `smtpsend` is effect-polymorphic over the
  transport.
- **What changed in the port.**  `lettre` (Rust) supplied the session
  shape and the transport split; Python's `smtplib` supplied the
  command surface.  Three things differ.  `lettre`'s transport is an
  enum of the connections it knows about, and here it is a trait,
  because STARTTLS needs a transport that can replace itself and a
  caller's own transport should be a first-class case.  Its `Message`
  builder is typed with a phantom state machine, so a message without a
  recipient does not compile; here the check is `smtpmsg.render`
  answering `SmtpNoRecipients`.  Its `Tokio`/`async-std` split does not
  exist at all: there is one set of functions, effect-polymorphic over
  the transport.
