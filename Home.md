
# Prerequisites
You must have the following:  
* a working Ceph cluster
* a host to act as a gateway (iSCSI target)  
* a host to act as a client (iSCSI initiator)
* lrbd installed on the gateway

For **Adding a Gateway** and **Adding a Target**
* another host to act as a second or redundant gateway

# Building a configuration
The lrbd configuration is a global configuration for all gateways and clients.  The gateway sections include the Ceph pools, RBD images, portals (i.e. network interfaces), static targets and authentication.  Within these sections are specific access definitions and restrictions for initiators.

Imagine the physical layout below with a single client acting as an initiator connecting via a gateway to a Ceph cluster.

![Physical Layout](/swiftgist/lrbd/wiki/diagrams/iscsi-physical.png)

For a first configuration, find the *simple.json* file located in /usr/share/doc/packages/lrbd/samples.  Copy this file to another location such as your home directory.  The file contains four sections which are targets, auth, portals and pools.  The purpose of the separate sections is to accommodate the myriad of configurations that iSCSI can support.

For your convenience, the contents of *simple.json* are displayed below.

```
{
    "targets": [
      {
        "host": "igw1",
        "target": "iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk"
      }
    ],
    "auth": [
        {
            "host": "igw1",
            "authentication": "tpg",
            "tpg": {
                "userid": "common1",
                "password": "pass1"
            }
        }
    ],
    "portals": [
        {
            "name": "portal1",
            "addresses": [ "172.16.1.16" ]
        }
    ],
    "pools": [
        {
            "pool": "rbd",
            "gateways": [
                {
                    "host": "igw1",
                    "tpg": [
                        {
                            "portal": "portal1",
                            "image": "archive"
                        }
                    ]
                }
            ]
        }
    ]
}
```

An experienced storage administrator may ask "Where's the Lun?".  Essentially, the mapped RBD image is the LUN.  Lrbd uses the Ceph terminology of pool and image, but uses the iSCSI terms target, initiator and portal.  The following diagram shows the relationship.

![Abstract Layout](/swiftgist/lrbd/wiki/diagrams/iscsi-abstract.png)

Note that this configuration is one portal within one target on one gateway accessing one image within one pool.  Before exploring more complex configurations, follow these instructions for customizing and applying the configuration.

### Pools
If you wish to use the default pool and RBD image, verify the following:  
* the rbd pool exists  
`# rados lspools`
* the archive image exists  
`# rbd -p rbd ls`


Otherwise, create your own pool and RBD image.  Update the pool and image in the pools section.

Update the *host* to match the hostname of the gateway.  

```php
"pools": [  
    {  
        "pool": "rbd",  
        "gateways": [  
            {  
                "host": igw1,   
                "tpg": [  
                    {  
                        "portal": "portal1",  
                        "image": "archive"
                    }  
                ]  
            }   
        ]   
    }  
]  
```

### Targets
Under the targets section, update the host to match the hostname of the gateway.  Replace the target with the output of **iscsi-name**.

```php
"targets": [
  {
    "host": igw1,
    "target": iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk,
  }
]
```

### Portals
Replace the address with a valid network address of the gateway host.

```php
"portals": [
    {
        "name": "portal1",
        "addresses": [ 172.16.1.16 ]
    }
]
```

### Auth
The authentication is set to **tpg**.  All initiators will use the same credentials to connect to this target.  Replace the *host* with the hostname of the gateway. Set the desired *userid* and *password* for CHAP authentication.


```php
"auth": [
    {
        "host": igw1,
        "authentication": "tpg", 
        "tpg": {
            "userid": common1, 
            "password": pass1
        }
    } 
]
```

Add comments if you wish using a '#'.  Any comments will be stripped when importing the configuration.

# Applying the configuration
Import the configuration and then query the configuration from a gateway host.  
`# lrbd -f ~/simple.json`  
`# lrbd -o`

The output will be similar to the following:

```
{
    "auth": [
        {
            "host": "igw1", 
            "authentication": "tpg", 
            "tpg": {
                "userid": "common1", 
                "password": "pass1"
            }
        }
    ], 
    "targets": [
        {
            "host": "igw1", 
            "target": "iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk"
        }
    ], 
    "portals": [
        {
            "name": "portal1", 
            "addresses": [
                "172.16.1.16"
            ]
        }
    ], 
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
}

```

Another option to display the configuration is

`# lrbd -l`

In this case, both outputs will be the same.  The **-o** displays all hosts while **-l** shows only entries relevant to this host.  This is most useful when determining whether a configuration is correct for a gateway.

Inspect the current configuration.  
`# targetcli ls`

The output will show nothing configured.

```bash
Loaded vhost_scsi kernel module.
Created '/sys/kernel/config/target/vhost'.
Loaded iscsi_target_mod kernel module.
Created '/sys/kernel/config/target/iscsi'.
Loaded tcm_loop kernel module.
Created '/sys/kernel/config/target/loopback'.
Loaded tcm_fc kernel module.
Created '/sys/kernel/config/target/fc'.
Loaded ib_srpt kernel module.
Created '/sys/kernel/config/target/srpt'.
Loaded tcm_qla2xxx kernel module.
Created '/sys/kernel/config/target/qla2xxx'.
o- / ..................................................................... [...]
  o- backstores .......................................................... [...]
  | o- fileio ............................................... [0 Storage Object]
  | o- iblock ............................................... [0 Storage Object]
  | o- pscsi ................................................ [0 Storage Object]
  | o- rbd .................................................. [0 Storage Object]
  | o- rd_mcp ............................................... [0 Storage Object]
  o- ib_srpt ....................................................... [0 Targets]
  o- iscsi ......................................................... [0 Targets]
  o- loopback ...................................................... [0 Targets]
  o- qla2xxx ....................................................... [0 Targets]
  o- tcm_fc ........................................................ [0 Targets]
  o- vhost ......................................................... [0 Targets]
```

Run the lrbd command to apply the saved configuration.  
`# lrbd`

The lrbd command outputs each rbd and targetcli command with its output.  

```bash
rbd -p rbd map archive
/dev/rbd0
modprobe vhost_scsi
modprobe iscsi_target_mod
modprobe tcm_loop
modprobe tcm_fc
modprobe ib_srpt
modprobe tcm_qla2xxx
modprobe target_core_rbd
targetcli /backstores/rbd create name=archive dev=/dev/rbd/rbd/archive
Created '/sys/kernel/config/target/vhost'.
Created '/sys/kernel/config/target/iscsi'.
Created '/sys/kernel/config/target/loopback'.
Created '/sys/kernel/config/target/fc'.
Created '/sys/kernel/config/target/srpt'.
Created '/sys/kernel/config/target/qla2xxx'.
Created RBD storage object archive using /dev/rbd/rbd/archive.
targetcli /iscsi create iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk
Created target iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk.
Selected TPG Tag 1.
Created TPG 1.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1/luns create /backstores/rbd/archive
Selected LUN 0.
Created LUN 0.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1/portals create 172.16.1.16
Using default IP port 3260
Created network portal 172.16.1.16:3260.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1/acls create iqn.1996-04.de.suse:01:e6ca28cc9f20
Created Node ACL for iqn.1996-04.de.suse:01:e6ca28cc9f20
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1/acls/iqn.1996-04.de.suse:01:e6ca28cc9f20 create 0 0
Created Mapped LUN 0.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1 set auth userid=common1 password=pass1
Parameter password is now 'pass1'.
Parameter userid is now 'common1'.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk/tpg1 set attribute authentication=1 demo_mode_write_protect=0 generate_node_acls=1
Parameter authentication is now '1'.
Parameter demo_mode_write_protect is now '0'.
Parameter generate_node_acls is now '1'.
```

Inspect the current configuration again.  
`# targetcli ls`

The output will look similar to the following:

```bash
o- / ..................................................................... [...]
  o- backstores .......................................................... [...]
  | o- fileio ............................................... [0 Storage Object]
  | o- iblock ............................................... [0 Storage Object]
  | o- pscsi ................................................ [0 Storage Object]
  | o- rbd .................................................. [1 Storage Object]
  | | o- archive .............................. [/dev/rbd/rbd/archive activated]
  | o- rd_mcp ............................................... [0 Storage Object]
  o- ib_srpt ....................................................... [0 Targets]
  o- iscsi .......................................................... [1 Target]
  | o- iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk .......... [1 TPG]
  |   o- tpg1 ........................................................ [enabled]
  |     o- acls ........................................................ [1 ACL]
  |     | o- iqn.1996-04.de.suse:01:e6ca28cc9f20 ................ [1 Mapped LUN]
  |     |   o- mapped_lun0 ......................................... [lun0 (rw)]
  |     o- luns ........................................................ [1 LUN]
  |     | o- lun0 ......................... [rbd/archive (/dev/rbd/rbd/archive)]
  |     o- portals .................................................. [1 Portal]
  |       o- 172.16.1.16:3260 .............................. [OK, iser disabled]
  o- loopback ...................................................... [0 Targets]
  o- qla2xxx ....................................................... [0 Targets]
  o- tcm_fc ........................................................ [0 Targets]
  o- vhost ......................................................... [0 Targets]
```

The import, editing or querying can be done on any Ceph client with lrbd installed. 
Applying the configuration will only make changes to the current host.  

Host specific configurations can be queried from another host.  For example, running the following from host **igw1**
  
`# lrbd -H igw2 -l` 

will display the configuration of host **igw2**.  Applying the configuration of another host is similar.  From a host **test1**, running

`# lrbd -H igw2`

applies the configuration from host **igw2**.  This allows investigation from separate hardware or temporary replacement of failed hardware without modifying the configuration.


# Expanding the configuration
Growing the configuration to match your requirements is straightforward.  Add the necessary entries often by copying an existing entry and making simple changes.  Be aware that a valid JSON structure needs a comma between elements but not after the last element in a list.

The following examples reference the simple.json in the previous section.php

### Adding an image
Create an image within the same pool.  
`# rbd -p rbd create data --size=2048`

Copy the tpg entry containing image, portal and initiator.  Change the image in the new entry, save your changes and apply. An initiator can access two RBD images from the same pool on the same gateway over the same network path.

```php
{
    "portal": "portal1",
    "image": "archive",
    "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
},
{
    "portal": "portal1",
    "image": data,
    "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
}
```

### Adding an initiator
Nearly identical to the adding an image, but change the initiator in the new entry.  Two different initiators can access the same RBD image on the same gateway over the same network path. 

```php
{
    "portal": "portal1",
    "image": "archive",
    "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
},
{
    "portal": "portal1",
    "image": "archive",
    "initiator": iqn.1991-05.com.microsoft:client.example.com
}
```


### Adding a portal
In the portals section, duplicate the portal entry and change the name and address.

```php
{
    "name": "portal1",
    "addresses": [ "172.16.1.16" ]
},
{
    "name": portal2,
    "addresses": [ 172.16.2.16 ]
}
```

Use the new portal name.  In this example, each initiator will use a dedicated network interface.

```php
{
    "portal": "portal1",
    "image": "archive",
    "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
},
{
    "portal": portal2,
    "image": "archive",
    "initiator": "iqn.1991-05.com.microsoft:client.example.com"
}
```


### Adding an address
In the portals section, provide a second address to an existing portal.  Any entry using this portal will provide redundancy across two network paths.

```php
{
    "name": "portal1",
    "addresses": [ "172.16.1.16", 172.16.2.16 ]
}
```

### Adding a tpg
Copy an existing gateway entry.  Maintain the same host and change any or all of portal, image and initiator.  This allows isolated paths from initiator to image.

```php
{
    "host": "igw1", 
    "tpg": [
        {
            "portal": "portal1",
            "image": "archive",
            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
        }
    ]
},
{
    "host": "igw1", 
    "tpg": [
        {
            "portal": portal2,
            "image": data,
            "initiator": iqn.1991-05.com.microsoft:client.example.com
        }
    ]
} 
```

### Adding a gateway
Similar to adding a tpg, copy an existing gateway entry.  Change the host of the new entry to the hostname of your second gateway.  Do not use this for redundancy.  This configuration is for two gateways with independent images.

```php
{
    "host": "igw1", 
    "tpg": [
        {
            "portal": "portal1",
            "image": "archive",
            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
        }
    ]
},
{
    "host": igw2, 
    "tpg": [
        {
            "portal": portal3,
            "image": data,
            "initiator": iqn.1991-05.com.microsoft:client.example.com
        }
    ]
} 
```

Add another portal entry for the address of the second gateway.

```php
{
    "name": "portal1",
    "addresses": [ "172.16.1.16" ]
},
{
    "name": portal3,
    "addresses": [ 172.16.1.17 ]
}
```


### Adding a pool
Duplicate a pool entry.  Update the pool and image.  Each image is accessed via the same network path.

```php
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
},
{
    "pool": car,
    "gateways": [
        {
            "host": "igw1", 
            "tpg": [
                {
                    "portal": "portal1",
                    "image": cement,
                    "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
                }
            ]
        } 
    ] 
}
```


### Adding a target
More than one gateway can advertise the same target providing redundancy.  This configuration requires a kernel that supports the **tpg_enabled_sendtargets** (formerly discoverable_while_disabled) and a **targetcli** that allows portal creation with non-existent addresses.  

Copy an existing gateway entry.  Change the **host** keyword to **target**.  Update the hostname to an iqn value.  Consider using **iscsi-name** as a template.  Change the embedded hostname (e.g. igw1 to any). Remove the portal.

```php
{
    "host": "igw1", 
    "tpg": [
        {
            "portal": "portal1",
            "image": "archive",
            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
        }
    ]
},
{
    target: iqn.2003-01.org.linux-iscsi.any.x86:sn.db7fc86c644, 
    "tpg": [
        {
            "image": "data",
            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20"
        }
    ]
} 
```

Update the targets section.  Add the new target with a list of hosts and portals.

```php
{
  "host": "igw1",
  "target": "iqn.2003-01.org.linux-iscsi.generic.x86:sn.abcdefghijk"
},
{
  hosts: [ 
      { "host": igw1, "portal": portal1 },
      { "host": igw2, "portal": portal4 }
  ],
  "target": "iqn.2003-01.org.linux-iscsi.any.x86:sn.db7fc86c644"
}
```

Update the portals section.  Add the new portal with the address list from both gateways.

```php
{
    "name": "portal1",
    "addresses": [ "172.16.1.16" ]
}
{
    "name": portal4,
    "addresses": [ 172.16.4.16 ]
}
```

When applied, each gateway will have two TPGs for the common target.  Note that a TPG is disabled on each gateway and contains the portal of the other gateway.

# Authentication
Iscsi authentication is flexible resulting in many possibilities.  The three possible top level settings are no authentication, tpg and acls.

### No authentication
No authentication means no initiator will require a username and password to access any luns for a specified host or target.  No authentication can be set explicitly or implicitly.  Specify a value of *none* for **authentication** to be set explicitly.  For example,

```php
{
    "host": "igw1",
    "authentication": none
}
```

Removing the entire auth section from the configuration will use no authentication implicitly.

### TPG authentication
For common credentials or a shared username/password, set **authentication** to *tpg*.  This setting will apply to all initiators for the associated host or target.  In this example, the same username and password are used for the redundant target and a target local to igw1.

```php
{
  "target": "iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant",
  "authentication": tpg,
  "tpg": {
      "userid": "common1",
      "password": "pass1"
  }
},
{
    "host": "igw1",
    "authentication": tpg,
    "tpg": {
        "userid": "common1",
        "password": "pass1"
    }
}

```

Redundant configurations will have the same credentials across gateways but are independent of other configurations.  In other words, luns configured specifically for a host and multiple redundant configurations can have a unique username and password for each.

One caveat to note is that any initiator setting will be ignored when using *tpg* authentication.  Using common credentials does not restrict which initiators may connect.  This configuration may be suitable in isolated network environments.

### ACL authentication
Lastly, set **authentication** to *acls* to assign unique credentials to each initiator for each host or target.  Additionally, only defined initiators are allowed to connect.  

```php
{
    "host": "igw1",
    "authentication": acls,
    "acls": [
        {
            "initiator": "iqn.1996-04.de.suse:01:e6ca28cc9f20",
            "userid": "initiator1",
            "password": "pass1",
        }
    ]
},

```
Independent of these three authentication settings is discovery authentication.  Discovery authentication requires credentials for browsing.  

Authentication for tpg, acls and discovery support mutual authentication.  Specifiying the mutual settings requires that the target authenticates against the initiator.  

Discovery and mutual authentication are optional.  These options can be present, but disabled allowing experimentation with a particular configuration.  Once settled, disabled entries can be removed.

For all the various possibilities, please see the examples in /usr/share/doc/packages/lrbd/samples.  

# Systemd service
The lrbd utility includes a service file.  Systemd will run lrbd on boot when the service is enabled.  To enable and start the service, run

`# systemctl enable lrbd`  
`# systemctl start lrbd`

The service is a one-shot service.  Any changes to the lrbd configuration do not propogate automatically.  To apply the changes without clearing the current configuration, run

`# systemctl reload lrbd`

The rationale for this behavior allows administrators to control when the configuration is applied to each gateway.

# Managing configurations
The configuration may be updated directly with **lrbd -e**.  The entire configuration can be output with **lrbd -o >** *filename* and maintained under your choice of version control.

Alternatively, the global configuration can be re-imported after making changes.  Running **lrbd -f** *filename* will replace any configuration stored within Ceph.  The advantage of this method is the input file may contain comments for complex configurations.

Lastly, configurations may be added cumulatively.  For instance, if two groups within an organization each have independent gateways and clients but wish to share the same Ceph cluster, multiple configurations can be maintained independently.  Each configuration must be valid by itself, but could be divided into separate files by pool or gateway.  One file could contain gateways A, B and C while another contains D and E.  

The first configuration is imported as normal with **lrbd -f** *ABC.config*.  The second configuration is added with **lrbd -a** *DE.config*.  The pools and authentication sections will be merged.  The targets and portals sections are replaced.  Depending on the configuration, either remove the targets and portals section from the *DE.config* or duplicate these sections in both files.  

The above example could also be executed with **lrbd -W** which wipes the configuration from Ceph and then executes **lrbd -a** for each file.

# Examples

The following examples are located in /usr/share/doc/packages/lrbd/samples.  Some are admittedly contrived, but show combinations that may more closely match your requirements.

### Redundant gateways

The requirement is to provide a highly available solution for an application accessing Ceph storage.  In this example, the image *city* is advertised from two gateways.  Each gateway has a single nic for iSCSI access.  The physical hardware could be the following:

![Physical Redundant Layout](/swiftgist/lrbd/wiki/diagrams/iscsi-redundant-physical.png)

The expected configuration would look like the following:

![Abstract Redundant Layout](/swiftgist/lrbd/wiki/diagrams/iscsi-redundant-abstract.png)

The sample is called 2gateways+no_authentication.json, which is shown below:

```
{
  "auth": [
    {
      "authentication": "none",
      "target": "iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant"
    }
  ],
  "targets": [
    {
      "hosts": [
          { "host": "igw1", "portal": "portal1" },
          { "host": "igw2", "portal": "portal2" }
      ],
      "target": "iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant"
    }
  ],
  "portals": [
      {
          "name": "portal1",
          "addresses": [ "172.16.1.16"]
      },
      {
          "name": "portal2",
          "addresses": [ "172.16.1.17" ]
      }
  ],
  "pools": [
    {
      "pool": "rbd",
      "gateways": [
        {
          "target": "iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant",
          "tpg": [
            {
              "image": "city"
            }
          ]
        }
      ]
    }
  ]
}
```

Running lrbd on the first gateway, *igw1*, will output the commands and respective outputs:

```
modprobe vhost_scsi
modprobe iscsi_target_mod
modprobe tcm_loop
modprobe tcm_fc
modprobe ib_srpt
modprobe tcm_qla2xxx
modprobe target_core_rbd
targetcli /backstores/rbd create name=city dev=/dev/rbd/rbd/city
Created '/sys/kernel/config/target/vhost'.
Created '/sys/kernel/config/target/iscsi'.
Created '/sys/kernel/config/target/loopback'.
Created '/sys/kernel/config/target/fc'.
Created '/sys/kernel/config/target/srpt'.
Created '/sys/kernel/config/target/qla2xxx'.
Created RBD storage object city using /dev/rbd/rbd/city.
targetcli /iscsi create iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant
Created target iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant.
Selected TPG Tag 1.
Created TPG 1.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant create 2
Created TPG 2.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg2 disable
The TPG has been disabled.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg1/luns create /backstores/rbd/city
Selected LUN 0.
Created LUN 0.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg2/luns create /backstores/rbd/city
Selected LUN 0.
Created LUN 0.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg1/portals create 172.16.11.16
Using default IP port 3260
Created network portal 172.16.1.16:3260.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg2/portals create 172.16.11.17
Using default IP port 3260
IP address 172.16.1.17 does not exist on this host.
Created network portal 172.16.1.17:3260.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg1 set attribute authentication=0 demo_mode_write_protect=0 generate_node_acls=1
Parameter authentication is now '0'.
Parameter demo_mode_write_protect is now '0'.
Parameter generate_node_acls is now '1'.
targetcli /iscsi/iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant/tpg2 set attribute authentication=0 demo_mode_write_protect=0 generate_node_acls=1
Parameter authentication is now '0'.
Parameter demo_mode_write_protect is now '0'.
Parameter generate_node_acls is now '1'.
```

To inspect the configuration, run

`# targetcli ls`

The output will be 

```
o- / ..................................................................... [...]
  o- backstores .......................................................... [...]
  | o- fileio ............................................... [0 Storage Object]
  | o- iblock ............................................... [0 Storage Object]
  | o- pscsi ................................................ [0 Storage Object]
  | o- rbd .................................................. [1 Storage Object]
  | | o- city .................................... [/dev/rbd/rbd/city activated]
  | o- rd_mcp ............................................... [0 Storage Object]
  o- ib_srpt ....................................................... [0 Targets]
  o- iscsi .......................................................... [1 Target]
  | o- iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant ............... [2 TPGs]
  |   o- tpg1 ........................................................ [enabled]
  |   | o- acls ....................................................... [0 ACLs]
  |   | o- luns ........................................................ [1 LUN]
  |   | | o- lun0 ............................... [rbd/city (/dev/rbd/rbd/city)]
  |   | o- portals .................................................. [1 Portal]
  |   |   o- 172.16.1.16:3260 .............................. [OK, iser disabled]
  |   o- tpg2 ....................................................... [disabled]
  |     o- acls ....................................................... [0 ACLs]
  |     o- luns ........................................................ [1 LUN]
  |     | o- lun0 ............................... [rbd/city (/dev/rbd/rbd/city)]
  |     o- portals .................................................. [1 Portal]
  |       o- 172.16.1.17:3260 .............................. [OK, iser disabled]
  o- loopback ...................................................... [0 Targets]
  o- qla2xxx ....................................................... [0 Targets]
  o- tcm_fc ........................................................ [0 Targets]
  o- vhost ......................................................... [0 Targets]
```

Note that tpg2 is disabled since this portal does not exist on gateway *igw1*.  Applying the same configuration on *igw2* will result in the reverse.  Tpg1 will be disabled and tpg2 will be enabled.

From the initiator, a discovery of *igw1* will output the following:

```
# iscsiadm -m discovery -t st -p 172.16.1.16
172.16.1.16:3260,1 iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant
172.16.1.17:3260,2 iqn.2003-01.org.linux-iscsi.igw.x86:sn.redundant
```

A discovery of *igw2* will give the same results.

Once discovered, both gateways can be logged into simultaneously with 

`# iscsiadm -m node  -L all`

And multipath will list both paths as separate devices.

```
# multipath -ll
3600140569accc1f6b1f3853bb38f8deb dm-0 SUSE,RBD
size=1.0G features='0' hwhandler='0' wp=rw
|-+- policy='service-time 0' prio=1 status=active
| `- 8:0:0:0 sdb 8:16 active ready running
`-+- policy='service-time 0' prio=1 status=enabled
  `- 9:0:0:0 sda 8:0  active ready running
```
