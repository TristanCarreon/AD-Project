
# Ticket #01: DNS Domain-Join / DC Locator Failure

**Status:** Resolved  
**Affected System:** `CLIENT01` (`10.0.2.50`)  
**Severity:** High  

## Symptom
`CLIENT01` cannot locate or contact the `corp.local` domain controller (`AD-LAB-DC01.corp.local`), throwing `Non-existent domain` on `nslookup` and `ERROR_NO_SUCH_DOMAIN` on `nltest`.

## Diagnostic Steps
1. Checked active IP and DNS configuration on `CLIENT01`:
   ```cmd
   ipconfig /all

nslookup corp.local
nltest /dsgetdc:corp.local

nslookup corp.local
nltest /dsgetdc:corp.local

