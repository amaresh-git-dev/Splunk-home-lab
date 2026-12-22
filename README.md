# Splunk Home Lab: Windows and Linux Log Monitoring

A personal lab for practising SOC analyst skills with Splunk.

## Setup
- Splunk Enterprise on Windows
- Windows logs collected: Security event log

## Dashboard: Monitor_Windows_Events
- Events over time by EventCode
- Top 10 Logon IDs
- Failed logons (4625)
- Top SYSTEM session events
- Recent events

![Dashboard](dashboard.png)

## What I learned
- Configuring a forwarder and indexer
- Fixing an inactive forward-server
- Writing SPL searches
