# Ticket #01: DNS Domain-Join / DC Locator Failure

**Status:** Resolved  
**Affected System:** `CLIENT01` (`10.0.2.50`)  
**Severity:** High  

## Symptom
`CLIENT01` cannot locate or contact the `corp.local` domain controller (`AD-LAB-DC01.corp.local`), throwing `Non-existent domain` on `nslookup` and `ERROR_NO_SUCH_DOMAIN` on `nltest`.

## Diagnostic Steps
1. Checked active IP and DNS configuration on `CLIENT01` with `ipconfig /all`.
   * *Finding:* **Preferred DNS Server** was pointed to `8.8.8.8` instead of `10.0.2.10`.
2. Tested internal DNS resolution and DC locator with `nslookup corp.local` and `nltest /dsgetdc:corp.local`.
   * *Finding:* Public DNS (`dns.google`) returned non-existent domain because external resolvers have no SRV or A records for `corp.local`.

<img width="496" height="367" alt="Screenshot 2026-12-16 173151" src="https://github.com/user-attachments/assets/0bec8cbf-1f4f-4d19-8c83-ce0dbe6ddbbf" />

## Root Cause
Misconfigured DNS client setting on `CLIENT01` (`8.8.8.8` instead of the internal AD-integrated DNS server on `DC01`).

## Resolution
1. Opened `ncpa.cpl` -> **Ethernet -> Properties -> IPv4** on `CLIENT01`.
2. Restored **Preferred DNS server** to `10.0.2.10` and flushed the local DNS cache (`ipconfig /flushdns`).
3. Created an IPv4 **Reverse Lookup Zone** (`2.0.10.in-addr.arpa`) on `DC01` with a PTR record for `10.0.2.10` (`AD-LAB-DC01.corp.local`) to resolve the initial `Server: UnKnown` timeout during `nslookup`.
4. Re-ran verification commands: `nslookup corp.local` and `nltest /dsgetdc:corp.local`.
   * *Verification:* `Server: AD-LAB-DC01.corp.local` (`10.0.2.10`) resolved `corp.local` immediately, and `nltest` successfully located `\\AD-LAB-DC01.corp.local`.

<img width="511" height="367" alt="Screenshot 2026-12-16 175042" src="https://github.com/user-attachments/assets/0b2eeb95-01d2-430f-a255-1e8af0b9dcc9" />
