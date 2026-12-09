# Fabric implementation checks

Use the target release's Fabric Manager guide for the enabled profiles and
complete job inputs.

## EVPN and gateway

- Extend the VirtualNetwork IP-VRF and Subnet MAC-VRF to the hub. Import
  and export `0:<l3_vni>` and `0:<l2_vni>` respectively, regardless of
  the peering AS. Carry VXLAN on UDP 4789 with type-3 ingress replication.
- OVN-Kubernetes serves the overlay gateway. The fabric only answers ARP
  for `gateway_ipv4` if it also serves that gateway. If it does, prefer
  the same MAC (`0a:58` plus the four gateway IPv4 bytes), or document the
  dual-MAC behavior and verify it in the lab.

## Physical worker ports and DHCP

- Branch on `network_attachment.interface.type`. For `physical`, locate
  the selected host port using the stored `target.host_name`,
  `network_attachment.interface.name` and `network_attachment.interface.mac_address`.
  Apply repairs Fabric DHCP over `ipam.physical_ipv4_cidrs` before moving
  that port to the Subnet. Keep the overlay and physical allocation paths
  isolated. Verify that fabric DHCP offers cannot leak to overlay VMs
  before sharing a segment.
- After OSAC signals `NetworkHandoffComplete`, `query_dhcp_lease` performs
  a read-only lookup for the requested MAC on the recorded Subnet or
  L2 segment. Check the canonical IPv4
  against the physical ranges and exclude the parent Subnet's network,
  broadcast and gateway. Report a missing or ambiguous lease as retryable.
- Delete reverses the selected port's attachment using the original input,
  including restoration to the provisioning network where the manager
  moved it from one. Keep shared Subnet DHCP enabled. Make cleanup safe
  when replayed. Some backends detach
  additional ports during apply. Document that behavior and any operator
  restoration it requires. Document how the provider enforces policy on
  physical ports.

## Traffic and policy

- DNAT covers all ports and protocols and takes the recorded routing
  domain along with the destination address. Route a CaaS API destination
  tagged `provider_management` in the provider management domain. Tenant
  destinations use their recorded VirtualNetwork and Subnet.
- Preserve the outside client's source on inbound DNAT. Traffic arriving
  from a VirtualNetwork through its NATGateway, including hairpin traffic,
  retains the NATGateway source as seen by the target. Replies follow the
  inbound translation even when the destination network has no NATGateway.
  New outbound connections use the source network's NATGateway. That SNAT
  rule allows no new inbound connections.
- Implement stateful SecurityGroup rules or ship documented no-ops for
  the SecurityGroup and VM Fabric attachment hooks. A stateless ACL
  cannot reproduce the reply semantics. Advertise `security_group_icmp`
  only when the manager supports it under the release contract, including
  its documented no-op allowance. The NetworkClass accepts ICMP only
  when every selected manager declares support. Port bounds are both
  present for TCP and UDP and absent for ICMP and `all`.
