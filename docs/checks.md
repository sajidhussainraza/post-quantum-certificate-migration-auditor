# Checks

## Algorithm inventory incomplete

Key `algorithm_inventory_complete`, severity critical, weight 20. You cannot migrate certificates you have not found. Fix: Inventory every certificate, algorithm, key size and owner.

## No hybrid or PQC plan

Key `hybrid_or_pqc_plan`, severity critical, weight 18. Classical-only chains face harvest-now-decrypt-later exposure. Fix: Plan hybrid classical+PQC chains for long-lived trust anchors.

## Larger PQC chain size not tested

Key `chain_size_tested`, severity high, weight 12. PQC signatures inflate handshakes and break middleboxes. Fix: Test full-chain size against clients, proxies and MTU limits.

## HSM lacks PQC support

Key `hsm_pqc_support`, severity high, weight 14. Keys that cannot move to PQC HSMs block the whole migration. Fix: Confirm HSM firmware roadmap for ML-DSA and ML-KEM.

## Renewal is not automated

Key `automation_renewal`, severity high, weight 12. Manual renewal cannot keep pace with shorter, larger certs. Fix: Automate issuance and renewal end to end.

## Crypto agility not tested

Key `crypto_agility_tested`, severity medium, weight 10. Hard-coded algorithms turn migration into a rewrite. Fix: Test algorithm swap in staging without code changes.

## Long-lived certificates not prioritised

Key `long_lived_certs_prioritised`, severity medium, weight 8. Root and code-signing certs outlive the quantum transition. Fix: Prioritise roots, intermediates and signing certificates first.

## Client compatibility not checked

Key `client_compatibility_checked`, severity low, weight 6. Legacy clients reject unknown signature algorithms. Fix: Check client support and plan dual-chain serving where needed.
