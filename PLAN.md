# Fix Plan: JBL MA Protocol Command ID Mismatch

## Root cause (confirmed against `docs/IPControl_MA_Series_v15.pdf`)
- The poll sends a power-status query (`23 00 01 F0 0D`, CmdID `0x00`).
- The AVR spec (p.1, "State changes") says the AVR *may send messages at other times*:
  it pushes the changed parameter's frame (e.g. Room EQ `0x0D`, RspCode `0x00` =
  "Status update") to connected controllers after front-panel/IR/CEC actions.
- The observed frame `02230d0001000d` is exactly a spec-conformant Room-EQ
  status notification — not a corrupted power response.
- `JBLMAClient._exchange` (custom_components/jbl_ma/media_player.py:151) has two defects:
  1. It performs a **single** `reader.read(256)`; if the notification and the real
     response arrive in separate TCP segments, the response is never read.
  2. It requires `parsed[0][0] == cmd_id`; any leading/extra unsolicited frame raises
     `JBLMAProtocolError`, failing the entire poll (power query is not guarded), so
     `media_player.jbl_ma9100hp` keeps stale state and power-state automations (e.g.
     BenQ X3000i sync via `remote.rm4_pro`) stop triggering.

## Target files
- `custom_components/jbl_ma/media_player.py` — `JBLMAClient` only
  (`_parse_frames`/`_split_frames`, `_exchange`, `async_get_status`).
- `tests/test_media_player_yaml.py` — new protocol unit tests (stdlib only, stubbed
  reader/writer — no sockets, matching existing test style).
- `README.md` — short "State change notifications" note in Protocol Reference.

## Steps

- [x] **1. Tolerant multi-frame reader** — `custom_components/jbl_ma/media_player.py`
  - Add `RESPONSE_TIMEOUT = 3.0` (spec: AVR answers within 3 s) and a
    `_parse_frames(raw) -> (frames, tail)` helper that splits complete
    `02 23 … 0D` frames and returns an incomplete tail instead of raising on
    partial reads; `_split_frames` reuses it (raises `JBLMAProtocolError` if a
    tail remains, preserving old behavior for callers).
  - Decoupling point: frame splitting is pure/sync and unit-testable without I/O.
  - Verify: `python3 -m unittest discover -s tests -v`

- [x] **2. `_exchange` reads until the requested CmdID arrives, buffers events** —
  `custom_components/jbl_ma/media_player.py`
  - Loop reads until a frame with `CmdID == requested` (and RspCode `0x00`) is found
    or the 3 s budget expires; accumulate a partial-frame tail across reads.
  - Non-matching frames are recorded in a caller-provided `events: dict[int, bytes]`
    (latest payload per CmdID) and logged at DEBUG — no more hard "command id
    mismatch" failure for unsolicited notifications.
  - Raise `JBLMAProtocolError` only when no matching frame arrived within the
    budget (message includes how many unsolicited frames were seen).
  - Verify: `python3 -m unittest discover -s tests -v`

- [x] **3. `async_get_status` falls back to captured notifications** —
  `custom_components/jbl_ma/media_player.py`
  - Pass one shared `events` dict to the power/mute/volume/source exchanges.
  - If an exchange yields no matching frame but an event for that CmdID was seen
    (e.g. power notification `02 23 00 00 01 01 0D`), use the event payload for
    that field; only raise when neither a response nor an event is available.
  - Verify: `python3 -m unittest discover -s tests -v`

- [x] **4. Regression tests for the reported frame** — `tests/test_media_player_yaml.py`
  - New `ProtocolTests` class with a fake reader/writer (no sockets):
    - notification `02230d0001000d` first, power response in a second read →
      poll succeeds, `is_on` correct, event recorded under CmdID `0x0d`;
    - two frames in one read → no mismatch error;
    - only the notification within timeout → `JBLMAProtocolError`, but
      `async_get_status` recovers `is_on` from a power event payload;
    - truncated first segment completed by the next read → parses;
    - `_split_frames` still raises on a genuinely truncated frame (old contract).
  - Verify: `python3 -m unittest discover -s tests -v` (all green, old tests intact)

- [x] **5. Docs + version bump + atomic commit**
  - `README.md`: one-line note under Protocol Reference that the AVR pushes
    state-change notifications and the integration now tolerates/buffers them.
  - `manifest.json` + `hacs.json`-level version `0.3.0 → 0.3.1` (bug fix).
  - Verify: `python3 -m unittest discover -s tests -v` exits 0.
  - Commit `PLAN.md` + code + tests + docs together on `main` (local only, no push).
