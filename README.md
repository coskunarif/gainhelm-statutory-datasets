# GainHelm Open Statutory Schedules & Benchmarks

Canonical Source: [GainHelm](https://gainhelm.com/)
Live Benchmarks Hub: [GainHelm 2026 Benchmarks](https://gainhelm.com/benchmarks/)

This repository publishes versioned, deterministic statutory thresholds, verified 2026 benchmarks, and a zero-dependency read-only MCP server used by GainHelm calculators.

## Included Datasets

- `datasets/statutory_schedules.json` (23 verified rows)
- `datasets/statutory_schedules.csv` (tabular export of the same schedule)
- `datasets/benchmarks.json` (21 verified benchmark rows)
- `datasets/benchmarks.csv` (tabular benchmark export)
- `mcp_server.py` (standalone pure-stdlib JSON-RPC 2.0 MCP server over stdio)
- `pyproject.toml` (PEP 621 package metadata with zero external dependencies)

## Local MCP Server Configuration (Claude Desktop / Cursor)

Add this snippet to `claude_desktop_config.json` or `.cursor/mcp.json` (set `cwd` to this bundle folder):

```json
{
  "mcpServers": {
    "gainhelm-statutory": {
      "command": "python3",
      "args": [
        "mcp_server.py"
      ]
    }
  }
}
```

## Official Primary-Source Citations

- **BLS OEWS SOC 15-1212 (Information Security Analysts) loaded hourly benchmark** ([Primary Source](https://www.bls.gov/oes/))
- **32 CFR Part 170 Regulatory Impact Analysis & C3PAO Scoping Benchmarks** ([Primary Source](https://www.federalregister.gov/))
- **45 CFR 160.404; 91 FR 3665 & 91 FR 66566** ([Primary Source](https://www.federalregister.gov/))
- **ISO/IEC 27006-1:2024 Stage 1 & Stage 2 Certification Benchmarks** ([Primary Source](https://www.iso.org/))
- **PCI DSS v4.0.1 QSA Report on Compliance (ROC) Scoping Benchmarks** ([Primary Source](https://www.pcisecuritystandards.org/))
- **AICPA SSAE 18 SOC 2 Type II CPA Firm Fee Benchmarks** ([Primary Source](https://www.aicpa-cima.com/))
- **DoD NIST SP 800-171 Assessment Methodology v1.2.1** ([Primary Source](https://www.acq.osd.mil/asda/dpc/cp/cyber/docs/safeguarding/NIST-SP-800-171-Assessment-Methodology-Version-1.2.1-6.24.2020.pdf))
- **AICPA SSAE 18 (AT-C Section 205) & Trust Services Criteria (TSP Section 100)** ([Primary Source](https://www.bls.gov/oes/))
- **32 CFR Part 170 (CMMC 2.0 Final Rule) & DFARS 252.204-7012 / 252.204-7021** ([Primary Source](https://www.bls.gov/oes/))
- **DFARS 252.204-7019 / 252.204-7020 & NIST SP 800-171 DoD Assessment Methodology v1.2.1** ([Primary Source](https://www.bls.gov/oes/))
- **ISO/IEC 27001:2022 & ISO/IEC 27006-1:2024 Mandatory Auditor-Day Tables** ([Primary Source](https://www.bls.gov/oes/))
- **45 CFR 160.404, 42 U.S.C. 1320d-5 (HITECH Act), 91 FR 3665 / 91 FR 66566 & 45 CFR Part 164 Subpart D** ([Primary Source](https://www.bls.gov/oes/))
- **PCI DSS v4.0.1 Standard (PCI SSC) & Requirement 11.3 / 11.4 Testing Rules** ([Primary Source](https://www.bls.gov/oes/))
- **FedRAMP Authorization Act (44 U.S.C. 3607) & NIST SP 800-53 Rev 5 Baselines** ([Primary Source](https://www.bls.gov/oes/))
- **HITRUST CSF v11.x Assurance Program Requirements (e1, i1, r2 Tiers) & HIPAA / NIST Mapping** ([Primary Source](https://www.bls.gov/oes/))
- **NIST SP 800-115 Technical Guide to Information Security Testing & PCI DSS Req 11.4** ([Primary Source](https://www.bls.gov/oes/))
- **NAIC Cyber Insurance Supplement & SEC Cybersecurity Risk Governance Rule (17 CFR 229.106)** ([Primary Source](https://www.bls.gov/oes/))
- **EU Digital Operational Resilience Act (Regulation (EU) 2022/2554 Articles 17, 26 & 28)** ([Primary Source](https://www.bls.gov/oes/))
- **NIST AI RMF 1.0 (15 U.S.C. 278h-1) & EU Artificial Intelligence Act (Regulation (EU) 2024/1689 Articles 6 & 43)** ([Primary Source](https://www.bls.gov/oes/))
- **SEC Final Rule 33-11216 (17 CFR 229.106 Regulation S-K Item 106 & Form 8-K Item 1.05 4-Business-Day Mandate)** ([Primary Source](https://www.bls.gov/oes/))

## Deterministic Verification

Run the included self-test script to verify row counts, benchmark datasets, MCP round-trips, and schema validity:

```bash
python3 verify_schedules.py
```
