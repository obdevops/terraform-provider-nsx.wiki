The DHCP_RELAY_AGENT resource allows the creation of Agents that are attached to the DHCP Relay.
All the CRUD functionalities are currently implemented.

#### Example Usage

```terra
resource "nsx_dhcp_relay" "example_relay" {
  ipsets = ["ipset-3"]
  fqdn = ["testdomain.paas.bskyb.com","testdomain2.paas.bskyb.com"]
  edgeid       = "edge-5"
  dhcpserverip = ["10.152.160.11","10.152.160.12"]
}

resource "nsx_dhcp_relay_agent" "name_for_resource" {
  edgeid       = "${nsx_dhcp_relay.example_relay.edgeid}"
  vnicindex    = "9"
  giaddress    = "10.72.232.200"
}
```

#### Argument Reference

The following arguments are supported:
* `edgeid` - (Required) The NSX Edge ID for the Distributed Logical Router (DLR) we wish to use. If used together with the dhcp_relay resource, the edgeid needs to be taken from that resource instead of hardcoding. This is important for dependency resolution.
* `vnicindex` - (Required) The VNIC Index.
* `giaddress` - (Optional) The gateway address of the subnet DHCP is being served to. Defaults to the vNic's primary address.
