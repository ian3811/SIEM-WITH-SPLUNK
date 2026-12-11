# SIEM-WITH-SPLUNK
## 🎯 Objective 1 : DNS LOG ANALYSIS

In this lab, we will:
- Learn how to ingest and analyze DNS logs in Splunk.
- Understand how to extract useful information such as DNS query types, source hosts, and common destinations.
- Practice building basic SPL (Search Processing Language) queries to investigate DNS activity.

---

## 🖥️ Lab Setup

- ✅ **Splunk**: Already installed and accessible.
- ✅ **Data Source**: JSON-formatted Zeek DNS logs.
## ⚙️ Steps to Upload DNS Log into Splunk

1. Go to Splunk Web → **Settings > Add Data**.
2. Choose **Upload** and select the file `dns.log`.
3. Set Source type: `json` or create a custom source type `dns`.
4. Index: Choose `main` or create a new index like `dns_lab`.
5. Finish the upload and confirm indexing.

6. <img width="1920" height="892" alt="1" src="https://github.com/user-attachments/assets/eff48c3c-27c9-46a7-a22a-b06e32e51b9f" />


---

## 🔍 Lab Tasks

Use SPL queries to answer the following:

### ✅Task 1: Identify the most frequently queried domain names
```spl
index=dns_lab sourcetype="json"
| stats count by query
| sort -count
```
<img width="1920" height="891" alt="2" src="https://github.com/user-attachments/assets/0defc58d-2309-4499-8f57-29afa0295ee2" />


### ✅Task 2: Find the most active user IPs generating DNS traffic
```spl
index=dns_lab sourcetype="json"
| stats count by "id.orig_h"
| sort -count
```
<img width="1920" height="891" alt="3" src="https://github.com/user-attachments/assets/3882e46c-6588-4382-aab5-6fb36332dc12" />

### ✅Task 3: Breakdown of DNS query types (A, AAAA, CNAME, PTR)
```spl
index=dns_lab sourcetype="json"
| stats count by qtype
```

<img width="1920" height="891" alt="4" src="https://github.com/user-attachments/assets/491d9424-7828-4ecb-bfc4-a3bbd19a981a" />


## 1. What does `qtype` mean?

`qtype` means **DNS Query Type**.

It tells you what kind of DNS information a computer is requesting.

The results show the following:

| Query Type | Count | Meaning |
|---|---:|---|
| AAAA | 642 | Requests an IPv6 address |
| A | 626 | Requests an IPv4 address |
| PTR | 618 | Requests a reverse DNS lookup |
| CNAME | Not shown | Requests a canonical name (alias) |

## 2. Understanding Each DNS Query Type

### A – A Record (IPv4)

A computer asks:

"What is the IPv4 address of google.com?"

Example response:

`142.250.x.x`

### AAAA – AAAA Record (IPv6)

A computer asks:

"What is the IPv6 address of google.com?"

Example response:

`2607:f8b0:...`

### PTR – Pointer Record (Reverse DNS)

A computer asks:

"Which hostname is associated with this IP address?"

Example:

`8.8.8.8` → `dns.google`

### CNAME – Canonical Name (Alias)

A computer asks for the canonical hostname behind an alias.

Example:
`www.example.com` → `example.com`

## 🎯 Objective 2: SSH LOG ANALYSIS

---

## 🎯 Objective

In this lab, we will:
- Learn how to ingest and analyze SSH logs using Splunk.
- Detect failed and successful SSH authentication attempts.
- Identify unusual SSH activity that may indicate brute force or unauthorized access.

---

## 🖥️ Lab Setup

- ✅ **Splunk**: Already installed and accessible.
- ✅ **Data Source**: JSON-formatted Zeek-style SSH logs.
- 🌐 **Log File**: Download and upload to Splunk using the steps below.

---

## ⚙️ Steps to Upload SSH Log into Splunk

1. Go to Splunk Web → **Settings > Add Data**.
2. Choose **Upload** and select `synthetic_zeek_ssh.json`.
3. Set Source type: `json` or create a new one `zeek:ssh`.
4. Index: Choose `main` or create a new index like `ssh_lab`.
5. Finish the upload and confirm indexing.

---

## 🔍 Lab Tasks

Use SPL queries to complete the following analysis:

### ✅Task 1: List the top 10 endpoints with failed SSH login attempts
```spl
index=ssh_lab sourcetype="json" auth_success=false
| stats count by "id.orig_h"
| sort -count
| head 10 (first 10 ip addresses)
```
<img width="1920" height="892" alt="5" src="https://github.com/user-attachments/assets/6e5ccabd-ebd7-44cc-b5f7-243d723207d5" />

### ✅Task 2: Find the number of total SSH connections
```spl
index=ssh_lab sourcetype="json"
| stats count as total_ssh_connections
```
<img width="1920" height="892" alt="6" src="https://github.com/user-attachments/assets/e98fde01-6eca-4a07-a799-7b071968692d" />

### ✅Task 3: Count all event types (successful, failed, no-auth, multiple-failed) seen in the logs
```spl
index=ssh_lab sourcetype="json"
| stats count by event_type
```
<img width="1920" height="892" alt="7" src="https://github.com/user-attachments/assets/66ec80ca-13cb-4616-9e55-66426f02e39a" />

## 🎯 Objective 3: HTTP LOG ANALYSIS

In this lab, you will:
- Learn how to ingest and analyze HTTP logs using Splunk.
- Detect client errors, server errors, and suspicious web activity.
- Identify large file transfers and suspicious URI access attempts.

---

## 🖥️ Lab Setup

- ✅ **Splunk**: Already installed and accessible.
- ✅ **Data Source**: JSON-formatted Zeek-style HTTP logs.
- 🌐 **Log File**: Download and upload to Splunk using the steps below.

---

## ⚙️ Steps to Upload HTTP Log into Splunk

1. Go to Splunk Web → **Settings > Add Data**.
2. Choose **Upload** and select `synthetic_zeek_http.json`.
3. Set Source type: `json` or create a new one `zeek:http`.
4. Index: Choose `main` or create a new index like `http_lab`.
5. Finish the upload and confirm indexing.

---

## 🔍 Lab Tasks

Use SPL queries to complete the following analysis:

### ✅ Task 1: Find the top 10 endpoints generating web traffic
```spl
index=http_lab sourcetype="json"
| stats count by "id.orig_h"
| sort -count
| head 10
```
<img width="1920" height="892" alt="1" src="https://github.com/user-attachments/assets/59e927ce-325e-4f53-b0da-8af6618332a9" />

### ✅Task 2: Count the number of server errors (5xx) observed
```spl
index=http_lab sourcetype="json" status_code>=500 status_code<600
| stats count as server_errors
```
<img width="1920" height="892" alt="2" src="https://github.com/user-attachments/assets/da87398a-d8a6-439c-9037-2e87f3c5e16b" />

### ✅Task 3: Identify User-Agents associated with possible scripted attacks
```spl
index=http_lab sourcetype="json" user_agent IN ("sqlmap/1.5.1", "curl/7.68.0", "python-requests/2.25.1", "botnet-checker/1.0")
| stats count by user_agent
```
<img width="1920" height="892" alt="3" src="https://github.com/user-attachments/assets/79f6c0f7-a9f7-4246-a127-dcf7f0ad3bd8" />

### ✅Task 4: Find large file transfers (greater than 500 KB)
```spl
index=http_lab sourcetype="json" resp_body_len>500000
| table ts "id.orig_h" "id.resp_h" uri resp_body_len
| sort -resp_body_len
```

<img width="1920" height="892" alt="4" src="https://github.com/user-attachments/assets/a40cf8dd-62dc-4c91-a198-57ab758a5724" />







