# 01 – Segmented Lab Network

## Objective
Build a separate lab network on an OpenWrt router (D-Link R32), control
exactly which networks may talk to which with firewall rules, and prove
the rules work with tests.

## Motivation
Attack tools and deliberately vulnerable VMs must not be able to reach my
personal devices or my home network. A mistake inside the lab should stay
inside the lab.

## Scope
In scope: two internal networks (lan and lab), firewall zones, rules
between them, testing with nmap.
Out of scope (later projects): VLAN tagging on a managed switch, IDS,
VPN.

## Design
(diagram goes here)

| Zone | Subnet          | May reach                        |
|------|-----------------|----------------------------------|
| lan  | 192.168.50.0/24 | everything, including lab        |
| lab  | 192.168.60.0/24 | internet only                    |
| wan  | from home router| nothing may initiate into it     |

## Success criteria
| # | Test                                   | Expected | Result |
|---|----------------------------------------|----------|--------|
| 1 | Lab device gets a 192.168.60.x address | yes      |        |
| 2 | Lab device reaches the internet        | yes      |        |
| 3 | Lab device opens router admin page     | blocked  |        |
| 4 | Lab device reaches the lan PC          | blocked  |        |
| 5 | Lab device reaches the home network    | blocked  |        |
| 6 | lan PC reaches the lab device          | yes      |        |

## Tools
OpenWrt 24.10.x (LuCI), nmap, Windows PC, phone or laptop as lab client.

## Steps
## Results
## Problems and what I learned
