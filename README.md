# VirusTotal_Hash_checking
# Hash Lookup & Reputation Check — Summary

**Author:** Vaishnavi Nagargoje  
**Date:** 2025-09-21  
**Repository:** VirusToatal_Hash_checking

---

## Summary
This document records a lightweight, *non-executive* reputation check I performed using a SHA256 hash obtained from MalwareBazaar. **At no point** did I download or run the actual malware sample — this work is purely hash-based and investigative.

- **Source of hash:** MalwareBazaar (abuse.ch)  
- **Verification performed:** VirusTotal GUI lookup (hash search)  
- **Action taken:** Only queried public threat-intel services by hash; no sample was downloaded or executed.

---

## Hash (example)
0fd1878b69312fbf748d3be8ba65b3431083985fcfe65a3b32a74a8ef69cdf89

## What I did (step-by-step)
1. Copied the SHA256 hash from MalwareBazaar.  
2. Searched the hash on VirusTotal (web UI).  
3. Reviewed the VirusTotal summary: vendor detection counts, top detection names, first-seen / last-seen dates, and any linked sandbox reports.  
4. Saved the VirusTotal report link and a screenshot of the results for evidence (see Evidence section).  
5. Did **not** attempt to download or execute the sample — all investigation was hash-only.

## Why use VirusTotal GUI (brief note)
- The **VirusTotal web UI** is quick and user-friendly for single-hash lookups — it provides aggregated vendor detections, community comments, and links to sandbox reports.
- However, for **deeper confidence** you should also consult other sources (MalwareBazaar, Hybrid-Analysis, OTX, passive DNS providers) or static / dynamic analysis reports when available.

- Safety & ethics
- **Do not download** the sample unless you have an isolated analysis environment (air-gapped VM with snapshots) and the necessary approvals.  
- Public submissions (e.g., uploading a sample to VirusTotal) can make the file and metadata widely available. Consider privacy and legal implications.
