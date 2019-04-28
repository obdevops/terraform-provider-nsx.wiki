The NAT_RULES resource allows the creation of NAT Rules that are attached to an ESG.
All the CRUD functionalities are currently implemented.

#### Example Usage

```terra
resource "nsx_nat_rule" "dnat_example" {
  edgeid = "edge-17"
  action = "dnat"
  description = "test"
  vnic = "0"
  original_address = "1.1.1.3"
  translated_address = "192.168.1.1"
  protocol = "tcp"
  original_port = 80
  translated_port = 80
}
```

#### Argument Reference

The following arguments are supported:
* `edgeid` - (Required) The NSX Edge ID for the ESG  we wish to use.
* `action` - (Required) Type of Rule: SNAT or DNAT.
* `enabled` - (Optional) Default: True
* `logging_eneabled` - (Optional) Default: False
* `vnic` - (Optional) Interface on which the translating is applied.
* `original_address` - (Optional) Default: "any". Original address or address range. Destination address for DNAT rules. Source address for SNAT rules.
* `translated_address` - (Optional) Default: "any". Translated address or address range.
* `dnat_match_source_address` - (Optional) Default: "any". Destination address to match for SNAT rules.
* `snat_match_destination_address`  - (Optional) Default: "any". Destination address to match for SNAT rules.
* `protocol` - (Optional) Default: "any". Protocol (Example: tcp, icmp)
* `icmp_type` - (Optional). Only supported when protocol is icmp.
* `original_port` - (Optional) Default: "any". Original Destination port.
* `translated_port` - (Optional) Default: "any". Translated port.
