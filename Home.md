# Prerequisites
You must have the following:  
* a working Ceph cluster
* a host to act as a gateway (iSCSI target)
* a host to act as a client (iSCSI initiator)
* lrbd installed on the gateway

# Building a configuration
The lrbd configuration is a global configuration for all gateways and clients. 

For the first configuration with static values, take a look at the *simple.json* file located in /usr/share/doc/packages/lrbd/samples.  Copy this file to another location such as your home directory.

The file is a JSON data structure containing four sections.  Update each section as required.

### Pools
If you wish to use the default pool and RBD image, verify the following:  
* the rbd pool exists  
`# rados lspools`
* the archive image exists  
`# rbd -p rbd ls`


Otherwise, create your own pool and RBD image.  Edit the pool and image values in the pools section.

Edit the host value to match the hostname of the gateway.  Edit the initiator value to match the client.  For Linux, find the value in /etc/iscsi/initiatorname.iscsi.

<pre>
    "pools": [
        {
            "pool": "rbd",
            "gateways": [
                {
                    "host": "igw1", 
                    "tpg": [
                        {
                            "portal": "portal1",
                            "image": "archive",
                            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
                        }
                    ]
                } 
            ] 
        }
    ]

</pre>
### Targets
Under the targets section, edit the host value to match the hostname of the gateway.  Replace the target value with the output of **iscsi-name**.

<pre>
    "targets": [
      {
        "host": "igw1",
        "target": "iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk"
      }
    ]
</pre>

### Portals
Replace the address with a valid network address of the gateway host.

<pre>
    "portals": [
        {
            "name": "portal1",
            "addresses": [ "172.16.1.16" ]
        }
    ]
</pre>

### Authentication
The authentication is set to **tpg**.  All initiators will use the same credentials to connect to this target.  Replace the host value with the hostname of the gateway. Set the desired *userid* and *password*.

<pre>
    "auth": [
        {
            "host": "igw1", 
            "authentication": "tpg", 
            "tpg": {
                "userid": "common1", 
                "password": "pass1"
            }
        } 
    ]
</pre>

Add comments if you wish using a '#'.  Any comments will be stripped while importing the configuration.

# Applying the configuration
Import the configuration and then query the configuration.  
`# lrbd -f ~/simple.json`  
`# lrbd -o`

The sections and keys will appear in a different order, but the contents will be identical.  Another option to display the configuration is

`# lrbd -l`

In this case, both outputs will be the same.  The **-o** displays all hosts while **-l** shows only entries relevant to this host.  This is most useful when determining whether a configuration is correct for a gateway.

Last, inspect the current configuration.  
`# targetcli ls`

Run the lrbd command and inspect again.  
`# lrbd`

The lrbd command outputs each rbd and targetcli command with its output.  

Inspect the current configuration again.  
`# targetcli ls`

The output will look similar to the following:
<pre>
o- / ..................................................................... [...]
  o- backstores .......................................................... [...]
  | o- fileio ............................................... [0 Storage Object]
  | o- iblock ............................................... [1 Storage Object]
  | | o- archive .............................. [/dev/rbd/rbd/archive activated]
  | o- pscsi ................................................ [0 Storage Object]
  | o- rd_mcp ............................................... [0 Storage Object]
  o- ib_srpt ....................................................... [0 Targets]
  o- iscsi .......................................................... [1 Target]
  | o- iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk .......... [1 TPG]
  |   o- tpg1 ........................................................ [enabled]
  |     o- acls ........................................................ [1 ACL]
  |     | o- iqn.1996-04.de.suse:01:e6ca28cc9f20 ................ [1 Mapped LUN]
  |     |   o- mapped_lun0 ......................................... [lun0 (rw)]
  |     o- luns ........................................................ [1 LUN]
  |     | o- lun0 ...................... [iblock/archive (/dev/rbd/rbd/archive)]
  |     o- portals .................................................. [1 Portal]
  |       o- 172.16.1.16:3260 .............................. [OK, iser disabled]
  o- loopback ...................................................... [0 Targets]
  o- qla2xxx ....................................................... [0 Targets]
  o- tcm_fc ........................................................ [0 Targets]
  o- vhost ......................................................... [0 Targets]
</pre>

# Expanding the configuration
### Adding an image
### Adding an initiator
### Adding a portal
### Adding a tpg
### Adding a gateway
### Adding a pool
### Adding a target

# Managing configurations
The configuration may be updated directly with **lrbd -e**.  The entire configuration can be output with **lrbd -o >** *filename* and maintained under your choice of version control.

Alternatively, the global configuration can be re-imported after making changes.  Running **lrbd -f** *filename* will replace any configuration stored within Ceph.  The advantage of this method is the input file may contain comments for complex configurations.

Lastly, configurations may be added cumulatively.  For instance, if two groups within an organization each have independent gateways and clients but wish to share the same Ceph cluster, multiple configurations can be maintained independently.  Each configuration must be valid by itself, but could be divided into separate files by pool or gateway.  One file could contain gateways A, B and C while another contains D and E.  

The first configuration is imported as normal with **lrbd -f** *ABC.config*.  The second configuration is added with **lrbd -a** *DE.config*.  The pools and authentication sections will be merged.  The targets and portals sections are replaced.  Depending on the configuration, either remove the targets and portals section from the *DE.config* or duplicate these sections in both files.  

The above example could also be executed with **lrbd -W** which wipes the configuration from Ceph and then execute **lrbd -a** for each file.