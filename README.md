# cain-42-sia-discovery-science

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

SIA / DG7 / CTD / CSP / RSD: how a colony discovers real improvements (decision-grade, sparse, confirm-to-decide).

**78 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it in under 60 seconds

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-sia-discovery-science && cd cain-42-sia-discovery-science
pip install cryptography
python3 verify_all.py            # 60 s: hash every file, check every Merkle root against its OMEGA seal,
                                 # re-run every fast verifier, then a random sample of slow ones
CAIN_AUDIT_SEED=my-seed python3 verify_all.py   # you choose the random sample
python3 verify_all.py --full     # re-run every bundle verifier (slow ones take minutes; see VERIFY_TIMING.json)
python3 verify_all.py ksr28      # one bundle, full
```

`verify_all.py` is ~200 lines of standard-library Python that you can read before running. It never modifies the repo: every verifier runs in a temporary copy. Our own run is in `REFERENCE_RESULTS.json`, so you can compare yours with ours. Failures are printed with their published explanation, not hidden. The last line reads `UNEXPLAINED FAILURES: 0`, or names each unexpected failure.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`ceil1-nonrecursive-control-ceiling-2026-12-01`](bundles/ceil1-nonrecursive-control-ceiling-2026-12-01/) | OMEGA-000001604 | 2026-12-01 |
| [`adv-falsify-1-campaign-audit-2026-12-01`](bundles/adv-falsify-1-campaign-audit-2026-12-01/) | OMEGA-000001569 | 2026-12-01 |
| [`depth-evaluation-hierarchy-2026-11-30`](bundles/depth-evaluation-hierarchy-2026-11-30/) | OMEGA-000001351 | 2026-12-01 |
| [`depth100-coverage-2026-12-01`](bundles/depth100-coverage-2026-12-01/) | OMEGA-000001340 | 2026-12-01 |
| [`sia21a-alias-gate-2026-11-30`](bundles/sia21a-alias-gate-2026-11-30/) | OMEGA-000001312 | 2026-11-30 |
| [`sia20m-guard-audit-2026-11-30`](bundles/sia20m-guard-audit-2026-11-30/) | OMEGA-000001261 | 2026-11-30 |
| [`frd-frontier-docket-2026-11-30`](bundles/frd-frontier-docket-2026-11-30/) | OMEGA-000001260 | 2026-11-30 |
| [`sia19v-mutation-audit-2026-11-30`](bundles/sia19v-mutation-audit-2026-11-30/) | OMEGA-000001255 | 2026-11-30 |
| [`pps-poisoned-pilot-2026-11-30`](bundles/pps-poisoned-pilot-2026-11-30/) | OMEGA-000001253 | 2026-11-30 |
| [`sia-cr-certify-retire-2026-11-30`](bundles/sia-cr-certify-retire-2026-11-30/) | OMEGA-000001251 | 2026-11-30 |
| [`sia18c-cost-aware-streaming-2026-11-30`](bundles/sia18c-cost-aware-streaming-2026-11-30/) | OMEGA-000001250 | 2026-11-30 |
| [`sia17s-streaming-discovery-2026-11-30`](bundles/sia17s-streaming-discovery-2026-11-30/) | OMEGA-000001249 | 2026-11-30 |
| [`sia13r-cv-shrinkage-2026-11-30`](bundles/sia13r-cv-shrinkage-2026-11-30/) | OMEGA-000001248 | 2026-11-30 |
| [`sia12m-pilot-audit-2026-11-30`](bundles/sia12m-pilot-audit-2026-11-30/) | OMEGA-000001183 | 2026-11-30 |
| [`sia11r-real-cladder-2026-11-30`](bundles/sia11r-real-cladder-2026-11-30/) | OMEGA-000001077 | 2026-11-30 |
| [`csp3-sesoi-boundary-2026-11-30`](bundles/csp3-sesoi-boundary-2026-11-30/) | OMEGA-000001072 | 2026-11-30 |
| [`bid-block-identifiability-2026-11-30`](bundles/bid-block-identifiability-2026-11-30/) | OMEGA-000001071 | 2026-11-30 |
| [`sia10c-segmented-factor-2026-11-30`](bundles/sia10c-segmented-factor-2026-11-30/) | OMEGA-000001070 | 2026-11-30 |
| [`bar1-sesoi-asymmetry-2026-11-30`](bundles/bar1-sesoi-asymmetry-2026-11-30/) | OMEGA-000001065 | 2026-11-30 |
| [`blv-blocked-variance-2026-11-30`](bundles/blv-blocked-variance-2026-11-30/) | OMEGA-000001064 | 2026-11-30 |
| [`csp2-protocol-replication-2026-11-30`](bundles/csp2-protocol-replication-2026-11-30/) | OMEGA-000001063 | 2026-11-30 |
| [`sia9c-rotating-contrast-2026-11-30`](bundles/sia9c-rotating-contrast-2026-11-30/) | OMEGA-000001059 | 2026-11-30 |
| [`blc-blocked-redecision-2026-11-30`](bundles/blc-blocked-redecision-2026-11-30/) | OMEGA-000001055 | 2026-11-30 |
| [`csp-confirm-to-decide-contrast-2026-11-30`](bundles/csp-confirm-to-decide-contrast-2026-11-30/) | OMEGA-000001056 | 2026-11-30 |
| [`sia8f-stopped-multifactor-2026-11-30`](bundles/sia8f-stopped-multifactor-2026-11-30/) | OMEGA-000001038 | 2026-11-30 |
| [`sia8c-sparse-contrast-2026-11-30`](bundles/sia8c-sparse-contrast-2026-11-30/) | OMEGA-000001037 | 2026-11-30 |
| [`ctd-confirm-to-decide-2026-11-30`](bundles/ctd-confirm-to-decide-2026-11-30/) | OMEGA-000001035 | 2026-11-30 |
| [`sia7c-contrast-shock-2026-11-30`](bundles/sia7c-contrast-shock-2026-11-30/) | OMEGA-000001032 | 2026-11-30 |
| [`xlt-cross-lineage-transfer-2026-11-30`](bundles/xlt-cross-lineage-transfer-2026-11-30/) | OMEGA-000001031 | 2026-11-30 |
| [`sia7f-multifactor-2026-11-30`](bundles/sia7f-multifactor-2026-11-30/) | OMEGA-000001030 | 2026-11-30 |
| [`dg7-decision-grade-2026-11-30`](bundles/dg7-decision-grade-2026-11-30/) | OMEGA-000001029 | 2026-11-30 |
| [`sia7-covariate-meta-2026-11-30`](bundles/sia7-covariate-meta-2026-11-30/) | OMEGA-000001028 | 2026-11-30 |
| [`sia6-heterogeneous-loading-2026-11-30`](bundles/sia6-heterogeneous-loading-2026-11-30/) | OMEGA-000001026 | 2026-11-30 |
| [`sia5-adaptive-discovery-2026-11-30`](bundles/sia5-adaptive-discovery-2026-11-30/) | OMEGA-000001025 | 2026-11-30 |
| [`b1r2-independent-replication-2026-11-30`](bundles/b1r2-independent-replication-2026-11-30/) | OMEGA-000001018 | 2026-11-30 |
| [`sia4-regime-transfer-2026-11-30`](bundles/sia4-regime-transfer-2026-11-30/) | OMEGA-000001016 | 2026-11-30 |
| [`b1r-second-order-replication-2026-11-30`](bundles/b1r-second-order-replication-2026-11-30/) | OMEGA-000001015 | 2026-11-30 |
| [`sia3-discovery-cost-2026-11-30`](bundles/sia3-discovery-cost-2026-11-30/) | OMEGA-000001009 | 2026-11-30 |
| [`sia2-sparse-discovery-2026-11-30`](bundles/sia2-sparse-discovery-2026-11-30/) | OMEGA-000001004 | 2026-11-30 |
| [`sia-1-adaptive-allocation-2026-11-30`](bundles/sia-1-adaptive-allocation-2026-11-30/) | OMEGA-000001001 | 2026-11-30 |
| [`rsd-rsi-decidability-2026-11-30`](bundles/rsd-rsi-decidability-2026-11-30/) | OMEGA-000000995 | 2026-11-30 |
| [`sel2-replication-2026-11-29`](bundles/sel2-replication-2026-11-29/) | OMEGA-000000908 | 2026-11-29 |
| [`sel1-selection-resolution-2026-11-29`](bundles/sel1-selection-resolution-2026-11-29/) | OMEGA-000000901 | 2026-11-29 |
| [`trg-triage-2026-11-29`](bundles/trg-triage-2026-11-29/) | OMEGA-000000866 | 2026-11-28 |
| [`rhv-review-value-2026-11-29`](bundles/rhv-review-value-2026-11-29/) | OMEGA-000000853 | 2026-11-28 |
| [`sap-standing-approval-2026-11-29`](bundles/sap-standing-approval-2026-11-29/) | OMEGA-000000849 | 2026-11-28 |
| [`qrg-quorum-registry-2026-11-28`](bundles/qrg-quorum-registry-2026-11-28/) | OMEGA-000000847 | 2026-11-28 |
| [`cev-evaluator-quorum-2026-11-29`](bundles/cev-evaluator-quorum-2026-11-29/) | OMEGA-000000845 | 2026-11-28 |
| [`pri-priority-anchor-2026-11-29`](bundles/pri-priority-anchor-2026-11-29/) | OMEGA-000000841 | 2026-11-28 |
| [`fdc-forecast-docket-2026-11-29`](bundles/fdc-forecast-docket-2026-11-29/) | OMEGA-000000837 | 2026-11-28 |
| [`vwt-value-weight-2026-11-29`](bundles/vwt-value-weight-2026-11-29/) | OMEGA-000000836 | 2026-11-28 |
| [`gbd-global-registry-2026-11-28`](bundles/gbd-global-registry-2026-11-28/) | OMEGA-000000835 | 2026-11-28 |
| [`rcp-run-passport-2026-11-28`](bundles/rcp-run-passport-2026-11-28/) | OMEGA-000000833 | 2026-11-28 |
| [`imb-input-manifest-2026-11-29`](bundles/imb-input-manifest-2026-11-29/) | OMEGA-000000831 | 2026-11-28 |
| [`pcg-proxy-constraint-2026-11-28`](bundles/pcg-proxy-constraint-2026-11-28/) | OMEGA-000000830 | 2026-11-28 |
| [`rbc-robust-conformal-2026-11-29`](bundles/rbc-robust-conformal-2026-11-29/) | OMEGA-000000829 | 2026-11-28 |
| [`dst-distinct-complete-2026-11-28`](bundles/dst-distinct-complete-2026-11-28/) | OMEGA-000000827 | 2026-11-28 |
| [`prm-provenance-market-2026-11-28`](bundles/prm-provenance-market-2026-11-28/) | OMEGA-000000824 | 2026-11-28 |
| [`man-trial-manifest-2026-11-29`](bundles/man-trial-manifest-2026-11-29/) | OMEGA-000000823 | 2026-11-28 |
| [`rfl-retrieval-flood-2026-11-28`](bundles/rfl-retrieval-flood-2026-11-28/) | OMEGA-000000821 | 2026-11-28 |
| [`ada-adaptive-conformal-2026-11-29`](bundles/ada-adaptive-conformal-2026-11-29/) | OMEGA-000000820 | 2026-11-28 |
| [`trb-tiebreak-capture-2026-11-28`](bundles/trb-tiebreak-capture-2026-11-28/) | OMEGA-000000819 | 2026-11-28 |
| [`cfi-conformal-forecast-2026-11-29`](bundles/cfi-conformal-forecast-2026-11-29/) | OMEGA-000000818 | 2026-11-28 |
| [`e469-ebq-experiment-queue-2026-11-28`](bundles/e469-ebq-experiment-queue-2026-11-28/) | OMEGA-000000817 | 2026-11-28 |
| [`reg-denominator-2026-11-28`](bundles/reg-denominator-2026-11-28/) | OMEGA-000000816 | 2026-11-28 |
| [`exs-experiment-set-2026-11-28`](bundles/exs-experiment-set-2026-11-28/) | OMEGA-000000814 | 2026-11-28 |
| [`cba-confirmation-allocation-2026-11-28`](bundles/cba-confirmation-allocation-2026-11-28/) | OMEGA-000000813 | 2026-11-28 |
| [`e468-evs-evaluation-commitment-2026-11-28`](bundles/e468-evs-evaluation-commitment-2026-11-28/) | OMEGA-000000812 | 2026-11-28 |
| [`e466-nfc-nonstationary-forecast-2026-11-28`](bundles/e466-nfc-nonstationary-forecast-2026-11-28/) | OMEGA-000000811 | 2026-11-28 |
| [`e467-rpl-reproduction-gate-2026-11-28`](bundles/e467-rpl-reproduction-gate-2026-11-28/) | OMEGA-000000810 | 2026-11-28 |
| [`e467-esr-escrow-lifecycle-2026-11-28`](bundles/e467-esr-escrow-lifecycle-2026-11-28/) | OMEGA-000000809 | 2026-11-28 |
| [`sib-provenance-vote-2026-11-28`](bundles/sib-provenance-vote-2026-11-28/) | OMEGA-000000808 | 2026-11-28 |
| [`evd-evaluation-cache-2026-11-28`](bundles/evd-evaluation-cache-2026-11-28/) | OMEGA-000000807 | 2026-11-28 |
| [`e466-prc-experiment-contract-2026-11-28`](bundles/e466-prc-experiment-contract-2026-11-28/) | OMEGA-000000805 | 2026-11-28 |
| [`e465-tse-test-set-escrow-2026-11-28`](bundles/e465-tse-test-set-escrow-2026-11-28/) | OMEGA-000000804 | 2026-11-28 |
| [`e465-cfs-calibrated-forecast-2026-11-28`](bundles/e465-cfs-calibrated-forecast-2026-11-28/) | OMEGA-000000803 | 2026-11-28 |
| [`e465-ebl-experiment-budget-ledger-2026-11-28`](bundles/e465-ebl-experiment-budget-ledger-2026-11-28/) | OMEGA-000000801 | 2026-11-28 |
| [`dsd-depth-scaling-2026-12-01`](bundles/dsd-depth-scaling-2026-12-01/) | OMEGA-000001344 |  |
