# Lab 02: DNS Resolution Analysis Using Windows CMD

## 1. Overview

This lab demonstrates DNS resolution using Windows Command Prompt and the nslookup utility.

DNS (Domain Name System) translates domain names into IP addresses and provides other domain-related information.

## 2. Objectives

- Perform basic DNS lookups.
- Identify IPv4 addresses using A records.
- Examine MX records.
- Identify authoritative name servers using NS records.
- Examine IPv6 addresses using AAAA records.

## 3. Tools Used

- Operating System: Windows 10/11
- Tool: Windows Command Prompt
- Utility: nslookup

## 4. Practical Commands

### Basic DNS Lookup

```cmd
nslookup example.com
```

### A Record Lookup

```cmd
nslookup -type=A example.com
```

### MX Record Lookup

```cmd
nslookup -type=MX example.com
```

### NS Record Lookup

```cmd
nslookup -type=NS example.com
```

### AAAA Record Lookup

```cmd
nslookup -type=AAAA example.com
```

## 5. DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| AAAA | Maps domain to IPv6 |

## 6. Results and Observations

The nslookup utility was used to query DNS information for example.com.

Actual results may vary depending on DNS server responses and network configuration.

Record the observed results from the practical exercises here.

## 7. Screenshots

Add your original screenshots in the screenshots directory.

- Basic DNS lookup
- A record lookup
- MX record lookup
- NS record lookup
- AAAA record lookup

## 8. Learning Outcomes

- Understood the purpose of DNS.
- Practiced DNS queries using nslookup.
- Explored common DNS record types.
- Learned how domain names are associated with network addresses and services.

## 9. Security and Privacy Note

This lab uses publicly available DNS queries for example.com.

It is a read-only educational exercise.

## 10. Conclusion

This lab provided hands-on experience with DNS resolution and common DNS record types using Windows Command Prompt.