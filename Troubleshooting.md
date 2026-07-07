🇬🇧 English | [🇳🇱 Nederlands](NL-Troubleshooting)

# Troubleshooting

## The add-on still looks/behaves old after updating

As of v1.0.19, the entry page is served with `Cache-Control: no-store`, so a stale
browser-cached page shouldn't happen anymore. If it still does: fully close and reopen the
add-on tab (or hard-refresh), and confirm the version shown next to the app name in the
header matches the version in **Settings → Add-ons → Anti-Matter**.

## Scan / camera issues

- **Camera doesn't open**: most browsers require HTTPS (or `localhost`) for camera access;
  accessing Home Assistant over plain HTTP on a remote host will block it. Use **Upload a
  photo** instead — fully offline, works everywhere.
- **Pinch-to-zoom doesn't do anything**: most phone cameras don't report a hardware zoom
  capability to the browser. Since v1.0.20 pinching always does *something* — it falls
  back to a software (CSS) zoom on the camera preview for framing, even without hardware
  support. This is a framing aid only; it doesn't change what the scanner actually reads.
- **Upload/Scan buttons inside the New/Edit dialog do nothing**: this was a real bug (fixed
  in v1.0.16) where those buttons tried to reopen the already-open code dialog. Make sure
  you're on v1.0.16 or later.

## Home Assistant Link

- **Device dropdown is empty**: see [Home Assistant Link](Home-Assistant-Link#if-the-dropdown-is-empty).

## Matter decode / DCL lookups

- The vendor/product name lookup against the CSA Distributed Compliance Ledger is
  best-effort: unassigned vendor IDs, offline environments, or a slow/unreachable DCL will
  simply show no official name — this is expected, not an error, and never blocks saving
  the code.

## Duplicate warnings

- If saving or restoring a code says it already exists, that's the built-in duplicate
  check (matching QR payload or manual/pairing code) — see
  [Features & Usage](Features#duplicate-detection).

## Still stuck?

Check the add-on's log (**Settings → Add-ons → Anti-Matter → Log**) for warnings or
errors, then [open an issue](https://github.com/Cl3tus/Anti-Matter-HA/issues) with what you
were doing, what you expected, and the relevant log lines (the log never contains your
actual pairing codes — those are redacted before being written).
