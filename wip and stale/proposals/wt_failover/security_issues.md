# WT failover security review

These findings retain their original IDs and scopes for `WT_FAILOVER_V2`.
Controls are specified in this proposal, without claiming an adopted SPEC fix or
verified fixing commit. The [verification report](security_verification.md)
separates bounded evidence, deployment assurance and inherited protocol gaps.

| Finding | Severity | Required control | Proposal location |
| --- | --- | --- | --- |
| 1. Pre-DIGGING closure loses a rescue signal | Critical | Exact frozen-duty discharge before initial PREPARE, five obligation records, final receipt and any inherited reset before cleanup | README 4.2, 5.2, 7.3 |
| 2. Cloned or stale backup equivocates | Critical | One designated target, synchronous complete journal, permanent source fence and durable identity installation; preserve voting history | Lifecycle; replica contract; rollover |
| 3. Deactivated WT retains wire authority | High | Selected version, head-bound wrappers, current-index validation and separate exact historical handlers | Wire contract; README 3.2, 7.4 |
| 4. Fragment export destroys recovery evidence | High | Mirror and retain exact fragment before output; verify complete transaction and final SAR delivery; retain fragment until setup retirement | README 9; replica contract |
| 5. Timeout races deliberate SAR delay | Medium | Both block silence and elapsed interval exceeding published SAR, routing, processing and observation budgets | Resource limits; README 4.1 |
| 6. Historical freshness exception is too broad | Medium | Only the two listed historical commit/gate age exceptions; preserve every other authorization, chain, head and SAR check | README 7.4 |
| 7. Parsing, ballot and storage exhaustion | Medium | Fixed byte ceilings, trusted admission, exact duplicate results, monotonic budgets, journals and recovery reservations | Resource limits; replica contract |
| 8. Threat-model integration is required | Medium | Adopt profile controls, assumptions, attack paths and audit mappings through coordinated SPEC and ADR changes | Security requirements |
| 9. Host substitutes recovery bytes after authentication | High | Authenticate retained ciphertext and decrypt that same immutable buffer | Replica contract; SV-01 |
| 10. Oversized or repeatedly replayed checkpoints exhaust resources | Medium | Bounded private replica image and fixed frames, capacity admission and one saved exact receipt; no host-selected recovery snapshot | Replica contract; SV-02 |
| 11. Colluding observers fabricate chain progress | High | Separate authenticated chain observation before claiming real-chain delay; preserve the base gap explicitly | README 1; SV-03 |
| 12. Conflicting intent locks prevent recovery | Medium | Common setup/head/round scope independent of intent collection; recover highest full proof or ABORT on five NONE reports | README 4.3, 6; SV-04 |
| 13. Independent redraw lowers delay or creates a second trial | Critical | Retain original mystery and actual counter exactly; no new recovery draw, historical credit or retry trial | Rollover; SV-06 |
| 14. Pre-freeze peer pings pass as post-activation evidence | Medium | Verify each peer's frozen sequence bound in new-head pongs and reached collections | README 8.2; SV-07 |

No finding ID is renumbered or reused. The detailed verification findings SV-01
through SV-07 retain their original scope. Hardware and interoperability tasks
remain assurance requirements. SV-03 remains an inherited protocol gap rather
than a trust assumption that remote observers are honest.
