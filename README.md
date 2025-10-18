# detections-and-hunts

This repository contains three defensive detections (Sigma, ELK, Suricata) and a small test harness to validate them locally. All rules are defensive and intentionally non-actionable — they look for suspicious indicators (unusually-named uploaded files, HTTP POSTs to upload endpoints, or common webshell file extensions) and raise alerts for analyst review.  

## Goals
- Provide clear, easily-reproducible detection rules you can adapt to your environment.
- Demonstrate how a red-team technique (e.g., unsafe uploads) can be detected and triaged.
- Offer quick tests and a short demo GIF to show the detection working without releasing any exploit payloads.

## How to use
1. Read the rule files (`sigma/`, `suricata/`, `elk/`).
2. Use the `tests/sample_http_logs.log` to simulate web requests and verify the ELK query or the Sigma rule (converted) triggers.
3. For Suricata, drop `suricata/tomcat_upload.rules` into Suricata's rules directory and restart Suricata against a pcap or live traffic for testing.  

## Testing (quick)
- **ELK:** Index `tests/sample_http_logs.log` into Elasticsearch or use Kibana console to run the `elk/tomcat_upload_elk_query.txt` query.
- **Sigma:** Convert the Sigma rule to your SIEM format (use `sigmac`) or run the rule logic manually against parsed logs.
- **Suricata:** Use `suricata -r sample.pcap -S suricata/tomcat_upload.rules` to check for alerts (generate sample.pcap from sanitized test traffic).



