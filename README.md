# detections-and-hunts
```


Notes: Adapt the field names to your ingestion pipeline (Common Schema, ECS). Consider filtering by unusual response codes or unexpected source IPs.


---


# tests/sample_http_logs.log


```
# Synthetic, sanitized Apache combined log format examples for testing
# NOTE: All IPs and hosts are redacted placeholders


<REDACTED_IP> - - [18/Oct/2025:10:11:12 +0000] "GET /index.html HTTP/1.1" 200 4523 "-" "Mozilla/5.0"
<REDACTED_IP> - - [18/Oct/2025:10:12:00 +0000] "POST /upload HTTP/1.1" 200 1234 "-" "Mozilla/5.0" filename="shell.war"
<REDACTED_IP> - - [18/Oct/2025:10:13:05 +0000] "POST /manager/text/deploy?path=/exploit HTTP/1.1" 201 12 "-" "curl/7.68.0"
<REDACTED_IP> - - [18/Oct/2025:10:14:15 +0000] "GET /images/logo.png HTTP/1.1" 200 2049 "-" "Mozilla/5.0"
```


Use these lines to verify the ELK query or a simple grep-based test will find lines with `.war` or `/manager/text/deploy`.


---


# tests/README.md


````markdown
# Testing the detection rules (local)


## Quick grep test (fast, no ELK)
Run this to find suspicious lines in the provided sample log:


```bash
grep -Ei "\.(war|jsp|php)|/manager/text/deploy" tests/sample_http_logs.log
```


## Test ELK query
1. Index `tests/sample_http_logs.log` into your Elasticsearch instance (filebeat or manual indexing).
2. Paste `elk/tomcat_upload_elk_query.txt` into Kibana dev console (adjust field names) and run.


## Test Sigma (manual)
1. Read `sigma/tomcat_upload_upload_detection.yml` and map `Url`/`Filename` to your log fields.
2. Use `sigmac` to convert Sigma to your SIEM format or evaluate the selection logic against parsed logs.


## Test Suricata
1. Generate a small pcap with sanitized HTTP requests (or use `tests/sample_pcap.pcap` if you create one).
2. Start Suricata with the custom rules directory including `suricata/tomcat_upload.rules` and run:


```bash
suricata -r tests/sample.pcap -S suricata/tomcat_upload.rules --pcap-file
```


Note: creating PCAPs of HTTP POSTs with file parts is simplest with curl against a local test server. Keep all testing local and authorized.
