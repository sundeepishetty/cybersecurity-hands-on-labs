# Delivery roadmap

Work is marked complete only after implementation and verification. No test results are claimed before tests are run.

## Phase 0 — Foundation
- [x] Establish repository and lab catalogue
- [ ] Add standard lab documentation and evidence structure

## Phase 1 — Monitoring and detection
### Lab 01: Wazuh SIEM
- [ ] Define isolated VM topology and resource requirements
- [ ] Deploy Wazuh using version-specific official documentation
- [ ] Enrol Linux and Windows endpoints
- [ ] Verify telemetry ingestion and agent health
- [ ] Trigger a benign test event, investigate alert and tune
- [ ] Capture sanitised evidence

### Lab 02: Authentication anomaly detection
- [ ] Configure audit policy on a lab endpoint
- [ ] Generate controlled failed logons using a synthetic account
- [ ] Identify relevant event fields and IDs for the selected OS
- [ ] Implement a threshold/time-window detection
- [ ] Test positive and negative cases; document triage

## Phase 2 — Investigation
### Lab 03: Phishing investigation
- [ ] Use synthetic email samples
- [ ] Parse headers and authentication results
- [ ] Extract and defang indicators without visiting links
- [ ] Produce an analyst triage report

### Lab 04: Network traffic analysis
- [ ] Select a benign, legally reusable PCAP
- [ ] Establish protocol and conversation baselines
- [ ] Investigate selected patterns using Wireshark filters
- [ ] Document observations and limitations

## Phase 3 — Exposure and application security
### Lab 05: Vulnerability management
- [ ] Deploy Greenbone/OpenVAS in an isolated lab
- [ ] Scan only owned lab targets
- [ ] Validate and prioritise findings
- [ ] Remediate a finding and retest

### Lab 06: OWASP Juice Shop
- [ ] Deploy the intentionally vulnerable app locally
- [ ] Define safe test boundaries
- [ ] Document selected issues, root causes and mitigations
- [ ] Retest fixes

## Phase 4 — Automation
### Lab 07: Python log analyser
- [ ] Define input schema and synthetic dataset
- [ ] Implement parsing, validation and aggregation
- [ ] Add unit tests and sample output
- [ ] Document limitations and usage

## Definition of done
Each lab needs reproducible setup, test cases, observed results, sanitised evidence, cleanup instructions and lessons learned.