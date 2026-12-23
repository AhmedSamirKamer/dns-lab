# DNS Lab

I built a small DNS lab on my own laptop with VMware to learn how DNS works on Windows Server. I did everything from the DNS Manager window, no PowerShell scripts. This repo is my notes and the screenshots I took while I was working through it.

## What this lab is

Two virtual machines on one host:

- A Windows Server 2025 server called `PDC` with IP 192.168.1.2. It is the domain controller for the domain `test.local`, and it also runs DHCP.
- A Windows 10 client called `PC-10` with IP 192.168.1.30, joined to `test.local`.

The server has the DNS role installed, so all the name resolution in the lab goes through it.

## The setup

1. Installed Windows Server 2025 in VMware and gave it a fixed IP (192.168.1.2).
2. Installed Active Directory Domain Services and made the server a domain controller for a new domain called `test.local`.
3. Installed the DNS role with the domain, so the DNS zone for `test.local` was created automatically.
4. Installed DHCP on the same server so the client gets its address and its DNS server from the server.
5. Installed Windows 10 in a second VM, joined it to `test.local`, and checked with `ipconfig /all` that it got 192.168.1.2 as its DNS server.

## What I built

Inside `test.local` I made a forward zone called `lab.test.local` and filled it with records:

- The zone starts with its own SOA and NS records pointing at `pdc.test.local`.
- A mail exchanger record: MX priority 10 for `mail.lab.test.local`.
- A text record: TXT with `v=spf1 -all`.
- Host (A) records: `files`, `web` and `mail` all on 192.168.1.2, `printer` on 192.168.1.60, `temp` on 192.168.1.61.
- Host (A) records for the two clients: `PC-10` on 192.168.1.30 and `PC-11` on 192.168.1.31.
- An alias (CNAME) called `www` that points at `files.lab.test.local`.
- An SRV record for `_http._tcp` pointing at `files.lab.test.local` on port 80.

I also made a reverse lookup zone called `1.168.192.in-addr.arpa` and put PTR records in it, so an IP address can be turned back into a name. When I created a host record I ticked the box that creates the matching PTR record for me.

For the aging part I turned on the Timestamp column in the DNS Manager so I could see which records had a real timestamp and which were static.

## What I tested

I checked my records from both machines with `nslookup` and `ping`:

- `nslookup -type=MX lab.test.local` returned `mail.lab.test.local` with priority 10.
- `nslookup -type=TXT lab.test.local` returned `v=spf1 -all`.
- `nslookup -type=SRV _http._tcp.lab.test.local` returned priority 10, weight 10, port 80 and the host `files.lab.test.local`.
- `nslookup www.lab.test.local` came back as an alias for `files.lab.test.local` with the address 192.168.1.2.
- `nslookup files.lab.test.local` and `ping files.lab.test.local` both answered from 192.168.1.2.
- On the client, `ipconfig /all` showed the IP address, the DHCP server and the DNS server all coming from the lab.
- `ipconfig /displaydns` showed the records the client had cached, and `ipconfig /flushdns` cleared them.

## What went wrong and how I fixed it

**The client could not resolve anything at first.** Its DNS server was set to 8.8.8.8, so every `nslookup` sat there and timed out. I set the DNS server by hand to 192.168.1.2 and lookups started working right away.

**The cache made `ping` and `nslookup` disagree.** I changed the `web` record to 192.168.1.99 to see what would happen. `nslookup` asked the server and got the new address, but `ping` still answered from 192.168.1.2 because the old answer was in the client cache. After `ipconfig /flushdns` they agreed. Then `ping` gave me "Destination host unreachable" instead of "could not find host", because now the name resolved and the address was just not there.

**`ipconfig /registerdns` refused to run.** In a normal Command Prompt it said the operation requires elevation. I opened Command Prompt as Administrator and it worked.

**A small typo cost me time.** I typed `ipconfig \all` instead of `/all` and got the help text. Same thing with an SRV query, where I wrote the query type and the name in one go and nslookup told me the query type was unknown. The name goes after the type, with a space.

**The Server line in nslookup changed.** When I ticked "Update associated pointer (PTR) record" on the `mail` host record, it replaced the PTR record for 192.168.1.2. After that `nslookup` showed `Server: mail.test.local` instead of `pdc.test.local`. The address was the same, but the name in front of it was different.

**Two zones both had a `files` record.** I had made a zone called `lab` as well as `lab.test.local`, and both of them had a record for `files`. So a lookup answered with 192.168.1.70 and I was looking at a different zone on screen, which confused me until I found the second zone.

**Aging and scavenging is set up but still pending.** My hand-made records are static, so they have no timestamp and never age. After `ipconfig /registerdns` the client's own record did get a real timestamp. I set the printer record's timestamp about 30 days back and ticked "Delete this record when it becomes stale", turned aging on for the zone (no-refresh 1 hour, refresh 1 hour) and turned scavenging on for the server (1 hour period). I have not seen the record actually deleted yet. It is still waiting for the refresh interval to pass, so I will update this part when it happens.

## What I learned

- A record that has no timestamp is static, and static records are never scavenged. Only records that register themselves get a timestamp.
- The client cache sits in front of the server. A change on the server does not show up in `ping` until the cache is flushed.
- `ping` and `nslookup` answer different questions. One uses the cache, the other asks the server directly.
- The zone you are looking at on screen is not always the zone that answers the query. Two zones with the same record name will do that to you.
- PTR records are easy to overwrite by accident when you tick the box on a new host record.
- The DNS server the client is pointed at decides everything. A public resolver cannot answer for `test.local`.

## Workbook

The workbook I worked from is in the `workbook` folder. It has the tasks I went through for each part, the commands I used, and my answers.

## Screenshots

![DNS console showing the lab.test.local zone](screenshots/01-dns-console-lab-zone.jpg)

The DNS Manager with `lab.test.local` open and all the records I made in it.

![SOA tab](screenshots/02-soa-tab.jpg)

The SOA tab for `lab.test.local`: serial, primary server, refresh, retry, expire and minimum TTL.

![New Host dialog with PTR box ticked](screenshots/03-new-host-with-ptr.jpg)

Creating the `temp` host record and letting it create the PTR record at the same time.

![Reverse zone PTR record](screenshots/04-reverse-zone-ptr.jpg)

The reverse zone `1.168.192.in-addr.arpa` with the PTR record for 192.168.1.2 pointing back to `pdc.test.local`.

![Reverse zone records with timestamps](screenshots/05-reverse-records-timestamps.jpg)

PTR records in the reverse zone, with the Timestamp column on. You can see which ones have a timestamp and which ones are static.

![TXT record lookup](screenshots/06-txt-spf-lookup.jpg)

`nslookup -type=TXT lab.test.local` returning `v=spf1 -all`.

![MX record lookup](screenshots/07-mx-lookup.jpg)

`nslookup -type=MX lab.test.local` returning `mail.lab.test.local` with priority 10, and the address behind it.

![SRV record lookup](screenshots/08-srv-lookup.jpg)

`nslookup -type=SRV _http._tcp.lab.test.local` returning priority 10, weight 10, port 80 and the host.

![CNAME lookup](screenshots/09-www-cname-lookup.jpg)

`nslookup www.lab.test.local` showing the alias and the address it points to.

![Client ipconfig /all](screenshots/10-client-ipconfig-all.jpg)

`ipconfig /all` on PC-10: address from DHCP, DHCP server 192.168.1.2, DNS server 192.168.1.2.

![Client with the wrong DNS server](screenshots/11-client-wrong-dns-server.jpg)

The same command on the client with 8.8.8.8 as the DNS server, before I fixed it.

![nslookup timing out](screenshots/12-nslookup-timeout-against-8-8-8-8.jpg)

What that looked like: `nslookup test.local` asking 8.8.8.8 and getting no answer.

![Server line showing mail](screenshots/13-server-line-shows-mail.jpg)

`nslookup` showing `Server: mail.test.local`. The PTR record for 192.168.1.2 had been overwritten by the mail host record.

![Two zones with a files record](screenshots/14-two-zones-with-files-record.jpg)

The lookup that gave me 192.168.1.70 for `files`, from the second zone, while I was looking at the first one.

![Cache makes ping and nslookup disagree](screenshots/15-cache-ping-vs-nslookup.jpg)

`ping web.lab.test.local` still answering 192.168.1.2 from the cache while `nslookup` already returns the new 192.168.1.99.

![After flushing the cache](screenshots/16-after-flushdns.jpg)

After `ipconfig /flushdns`, `ping` used the new address and failed with "Destination host unreachable".

![registerdns needs elevation](screenshots/17-registerdns-needs-elevation.jpg)

`ipconfig /registerdns` in a normal Command Prompt: the requested operation requires elevation.

![registerdns as administrator](screenshots/18-registerdns-elevated.jpg)

The same command in an elevated Command Prompt, where the registration started.
