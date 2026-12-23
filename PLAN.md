# Lab plan

A small office network on real Cisco hardware: three 2821 routers and two Catalyst 3560 switches. It is built in four releases, and each one leaves a working, documented network.

## Topology

```
          home router / internet
                   |
                  R1   edge: DHCP, NAT, filtering
                   |
 oberon (Linux) - SW1 ======== SW2
                   |            |
                  R2 --------- R3
            HSRP active     HSRP standby
```

`====` is a two-cable trunk between the switches. R1 is the gateway for every VLAN in release 1. In release 2 that job moves to R2 and R3, which share one gateway address.

Known weak point: if SW1 fails, the lab loses the internet.

## Milestones

### Release 1: the office is online

- [ ] 1. Baseline and wipe R1 (done), R2, SW1 and SW2
- [ ] 2. Diagram, address plan and hardening template
- [ ] 3. VLANs, trunking, spanning tree and inter-VLAN routing
- [ ] 4. DHCP and NAT to the internet, first troubleshooting report

### Release 2: it survives failure

- [ ] 5. Nightly config backups with Python and netmiko
- [ ] 6. OSPF across R1, R2 and R3 with a timed failover
- [ ] 7. HSRP on R2 and R3, second troubleshooting report
- [ ] 8. ACLs, then a stateful firewall at the edge

### Release 3: someone is watching it

- [ ] 9. Syslog, NTP, SNMP and DNS, with Ansible; AI log analysis scored against known faults; third troubleshooting report
- [ ] 10. Read-only AI troubleshooting agent

### Release 4: it reaches the cloud

- [ ] 11. AWS network built with Terraform and joined to the lab by VPN, fourth troubleshooting report
- [ ] 12. Final README and demo video

## Rules

- No passwords, hashes, SNMP strings or API keys in this repository. Raw configs stay off it.
- Every device is configured by hand before anything is automated.
- AI output is checked against the device, and wrong answers are published too.
