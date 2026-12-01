- How DNS resolving works?
![dns resolving diagram](dns_resolving.png)

Let's understand each of these components, 
| Component | Responsibility |
|---|---|
| Your computer | Requests the IP address of a domain |
| Recursive DNS resolver | Finds the IP address on behalf of your computer |
| Root DNS server | Directs the resolver to the correct Top-Level Domain (TLD) servers |
| TLD DNS server | Directs the resolver to the domain's authoritative name servers |
| Authoritative DNS server | Provides the actual DNS record, such as the domain's IP address |

Explain more in step by step,
....................

Try DNS resolution using Linux commands,
```bash
sudo apt install dnsutils
dig @1.1.1.1 google.com
dig +trace google.com
```

Let's discuss about DNS query record types...

- Queries DNS and shows the resolution result: query section, answer section
   (A/AAAA records), and TTL.
- `dig` is more verbose and scriptable; `nslookup` is simpler and older.