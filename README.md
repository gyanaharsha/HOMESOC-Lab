# HomeSOC lab

A small practice network for learning SOC work. It has a Windows domain, a SIEM and a machine to attack from.

I started it in June 2026 and it is still in progress.

## Layout

| Machine | Role | Runs on |
| --- | --- | --- |
| DC01, Windows Server 2022 | Domain controller for `lab.local` | Azure free tier |
| Ubuntu Server 22.04, ARM64 | Elastic SIEM and Kibana | UTM on a MacBook Pro M2 |
| Kali Linux, ARM64 | Attack machine | UTM on the same MacBook |

The domain has 15 users in four organisational units: IT (3), Finance (4), HR (4) and Management (4).

## What is done

- 6 June 2026: created the three machines, the domain and its users.
- 7 June 2026: installed Elastic SIEM and Kibana on the Ubuntu server.

## What went wrong, and the fix

| Problem | Cause | Fix |
| --- | --- | --- |
| Wazuh would not install | The installer does not support ARM64 | Used Elastic SIEM |
| Splunk would not install | There is no ARM64 package | Used Elastic SIEM |
| Windows Server would not boot in UTM | The SCSI interface did not work under emulation | Moved the domain controller to Azure |
| Kali failed halfway through an upgrade | Corrupted `.deb` files, and packages with no ARM64 build | Deleted the cached files and removed the broken meta-packages |
| Kali rejected its repository key (`NO_PUBKEY`) | The UTM Gallery image was out of date | Reinstalled `kali-archive-keyring` |
| `ping` was missing on Ubuntu | The minimal install leaves it out | Installed `iputils-ping` |

## Next

- Send Windows and Linux logs to Elastic.
- Run a few attacks from Kali and write detection rules for them, mapped to MITRE ATT&CK.
- Build Argus, a tool that reads Elastic alerts and uses an LLM to draft a first triage note for an analyst to check.

Everything here runs against machines I own.
