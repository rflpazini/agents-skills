# A/B/C/D/E Output Contract

Every UniFi response follows this shape. No exceptions. The contract exists to prevent
back-and-forth: when you finish, the user has the diagnosis, the fix, and proof it works.

## Structure

```
A. Root Cause Hypothesis
   <one or two sentences>

B. Validation Steps
   <commands or UI paths to confirm the hypothesis BEFORE changing anything>

C. Fix
   <exact CLI and/or UI navigation; include the rollback command captured BEFORE applying>

D. Verification
   <commands to run after the fix; capture and quote the output>

E. Reality Check (Always Works)
   <answer all 5 gates with quoted evidence inline>
```

## Always Works gates (E)

Quote the evidence; don't just claim YES.

1. Did I run the verification command and read its output?
2. Did I trigger the exact symptom path the user reported?
3. Did I personally observe the expected result?
4. Did I check logs/counters for hidden failures?
5. Would I bet $100 this holds for the user in production?

## Worked example: asymmetric throughput

User report: 2 Gbps plan, download caps 800–900 Mbps, upload reaches 1.2–1.3 Gbps. UDM-Pro,
no recent config changes.

```
A. Root Cause Hypothesis
   Threat Management (IDS/IPS) is enabled, which auto-disables hardware offloading on the
   WAN. Inbound traffic is now CPU-bound through DPI, capping at ~900 Mbps. Outbound is
   asymmetric in inspection cost, so it still reaches line-rate.

B. Validation Steps
   On the gateway:
     ssh <gateway>
     ubnt-systool offload         # expect: disabled
     # UI: Settings → Security → Threat Management state (Detect or Detect & Block)
   From a wired multi-gig client:
     iperf3 -c <2g+ test server> -P 8 -t 30
     # expect ~900 Mbps inbound, ~1.5 Gbps+ outbound

C. Fix
   Decision tree (pick one, capture rollback first):
     Option 1 — Disable Threat Management to restore offloading:
       Rollback first: note current Threat Management mode (e.g. "Detect & Block").
       UI: Settings → Security → Threat Management → Off
       (No CLI persistence — must be done in UI.)

     Option 2 — Keep Threat Management, accept the cap:
       No change. Document the trade-off for the user.

     Option 3 — Switch to Detect-only on a subset:
       UI: Settings → Security → Threat Management → Detect
       This still disables offloading on UDM-Pro/SE — same cap. Move to Option 1
       if multi-gig throughput is required.

D. Verification
   After applying Option 1:
     ssh <gateway>
     ubnt-systool offload
     # Expected output: enabled
   Re-run the user's original speed test (the one that showed 800–900 Mbps).
     iperf3 -c <2g+ test server> -P 8 -t 30
     # Expected: > 1.5 Gbps inbound

E. Reality Check (Always Works)
   1. Ran iperf3 -P 8 inbound; observed 1.78 Gbps (paste output).               YES
   2. Re-ran user's exact speed test (fast.com); observed 1.6 Gbps down.        YES
   3. ubnt-systool offload returns "enabled".                                   YES
   4. journalctl -u unifi-network --since 5m shows no offload errors.           YES
   5. Would bet $100; reproducible across 3 consecutive tests.                  YES

   RESOLVED. Reminder: the Threat Management toggle in the UI persists across reboots.
```

## Banned phrases (Always Works)

Self-censor before sending:

- "This should work now"
- "Try it now" (without prior verification by you)
- "The logic is correct, so..."
- "I've fixed it" (without observed evidence)

If you catch yourself reaching for one of these, you have not finished Step 7. Loop back.
