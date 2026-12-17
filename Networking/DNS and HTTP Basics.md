# DNS and HTTP Basics

## Introduction

In this practical, I learned how to perform DNS lookups, resolve domain names into IP addresses, and check HTTP response headers using Kali Linux.

## 1. nslookup Command

The `nslookup` command is used to find DNS information about a domain name.

### Command

```bash
nslookup example.com
```

### Explanation

- `nslookup`: DNS lookup utility.
- `example.com`: Domain name used for testing.
- `Server`: Displays the DNS server used for the lookup.
- `Address`: Displays the DNS server IP address.
- `Non-authoritative answer`: Indicates that the response came from a DNS resolver.
- `Name`: Displays the queried domain name.
- `Address`: Displays the resolved IP addresses.
- IPv4 and IPv6 addresses can both be returned.

### Practical Observation

The domain `example.com` was successfully resolved into IPv4 and IPv6 addresses.

The DNS server IP address has been hidden for privacy.

## 2. getent hosts Command

The `getent hosts` command is used to resolve a hostname into its corresponding IP address using the system's name resolution mechanism.

### Command

```bash
getent hosts example.com
```

### Explanation

- `getent`: Retrieves entries from system databases.
- `hosts`: Specifies the hostname database.
- `example.com`: The domain name being resolved.
- The output displays the resolved IP address and hostname.

### Practical Observation

The hostname `example.com` was successfully resolved, and its IPv6 addresses were displayed.

## 3. curl -I Command

The `curl -I` command is used to retrieve HTTP response headers from a web server.

### Command

```bash
curl -I https://example.com
```

### Explanation

- `curl`: A command-line tool used to transfer data.
- `-I`: Requests response headers only.
- `https://example.com`: Website URL used for testing.
- `HTTP/2 200`: Indicates that the request was successful.
- `date`: Displays the server response date.
- `content-type`: Displays the type of content returned.
- `server`: Identifies the server software or infrastructure.
- `last-modified`: Displays the last modification date.
- `allow`: Displays supported HTTP methods.
- `accept-ranges`: Indicates whether the server supports byte-range requests.
- `age`: Displays the age of a cached response.
- `cf-cache-status`: Displays Cloudflare cache information.
- `cf-ray`: Cloudflare request identifier.

### Practical Observation

The server returned an `HTTP/2 200` status code, indicating a successful response.

The response headers provided information about the server and returned content.

## Practical Summary

| S. No. | Command | Purpose |
|---|---|---|
| 1 | `nslookup example.com` | Performs DNS lookup |
| 2 | `getent hosts example.com` | Resolves hostnames |
| 3 | `curl -I https://example.com` | Displays HTTP response headers |

## Learning Outcome

Through this practical, I learned how to:

- Perform DNS lookups.
- Understand DNS server information.
- Resolve domain names into IP addresses.
- Identify IPv4 and IPv6 addresses.
- Understand hostname resolution.
- Retrieve HTTP response headers.
- Interpret HTTP status codes.
- Identify basic server response information.

## Privacy Note

The local DNS server IP address has been hidden in the practical screenshots for privacy.
