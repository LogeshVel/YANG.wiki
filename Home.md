**Model Driven Programmability**

![image](https://user-images.githubusercontent.com/69865283/215519498-81b2a927-f7b6-4a03-9390-6502592c5c54.png)

![image](https://user-images.githubusercontent.com/69865283/215519610-668542c1-40e7-4846-b864-0ab5ef21ccc2.png)


# YANG

YANG is a **data modeling language**. The YANG model defines a hierarchical data structure, which can be used for operations based on network configuration management protocols (such as NETCONF/RESTCONF). The operations include configuration, status data, remote procedure calls (RPCs), and notifications.

A module defines a single data model. However, a module can reference definitions in other modules and submodules by using the import statement to import external modules or the include statement to include one or more submodules. Additionally, a module can augment another data model by using the augment statement to define the placement of the new nodes in the data model hierarchy and the when statement to define the conditions under which the new nodes are valid. A module uses the feature statement to specify parts of a module that are conditional and the deviation statement to specify where the device’s implementation might deviate from the original definition.

![image](https://user-images.githubusercontent.com/69865283/215320645-1f017697-5292-4d9c-a6b1-579514243650.png)

![image](https://user-images.githubusercontent.com/69865283/215519854-814e305f-f99c-44d7-862d-f46b869511c4.png)

![image](https://user-images.githubusercontent.com/69865283/215520032-fb83756c-6e60-4bac-bc05-bd685b324f47.png)


## Standard model

```Standard model are those developed to be used on any vendor devices.``` Openconfig, ietf are someones who creates the standard model,

The below is the yang model for the network device interfaces developed by the ietf groups(standard model) using the yang language.

![image](https://user-images.githubusercontent.com/69865283/215320800-f9ac44da-4e5c-49a1-b651-6842d618acc6.png)


## Native models

```Native models are those developed by the specific vendors (cisco, juniper,..) for their devices.```

The below is the yang model specific to the Cisco IOS-XE devices interfaces

![image](https://user-images.githubusercontent.com/69865283/215321020-49308a66-ffde-49d0-9a65-830485fd70cc.png)

In this [Github page](https://github.com/YangModels/yang), the standard and native yang models are centrally organized.

# pyang

In order to make sense out of the yang files(show above) we need to know the yang language but that is primarily required for those who develop those data models but for those whose uses that we can use some libraries to make sense out of it.

For that we will be using the ```pyang``` - python lib.

![image](https://user-images.githubusercontent.com/69865283/215321749-4f27979b-4770-4d15-9e15-26bb318ff727.png)

[Reference](https://aristanetworks.github.io/openmgmt/examples/pyang/)


# NETCONF

```
SSH XML port 830
```

[Cisco ref](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/168/b_168_programmability_cg/NETCONG_YANG.pdf)

![image](https://user-images.githubusercontent.com/69865283/215322014-84f4bac5-3eea-4c8d-9c91-1847b1e30e9e.png)

![image](https://user-images.githubusercontent.com/69865283/215322051-e986d6a3-e90d-453c-a711-b5e1f2ee9296.png)

![image](https://user-images.githubusercontent.com/69865283/215322064-3aedb41b-ebcb-444b-85f8-46b5fde13016.png)

![image](https://user-images.githubusercontent.com/69865283/215322075-e073149d-939e-4e82-9633-f17d2969c49b.png)

![image](https://user-images.githubusercontent.com/69865283/215322086-c1364797-e8af-4178-a88d-4b9df20c1d5e.png)

![image](https://user-images.githubusercontent.com/69865283/215322106-a97acef1-ddfd-46dd-a9f6-3da6609add28.png)

![image](https://user-images.githubusercontent.com/69865283/215322120-2631d402-ed50-43bb-8638-9343f62cc162.png)

![image](https://user-images.githubusercontent.com/69865283/215322127-ab8075e5-960f-4cae-a57d-04a07b5f54f3.png)

![image](https://user-images.githubusercontent.com/69865283/215322135-b2bd8ac2-f80e-4aeb-84fb-49ce7de609f6.png)

![image](https://user-images.githubusercontent.com/69865283/215322141-05320d04-62e0-4a74-8db3-73ef3675908c.png)

![image](https://user-images.githubusercontent.com/69865283/215322149-f05f0631-7189-47e4-9332-961af8536577.png)

![image](https://user-images.githubusercontent.com/69865283/215322181-4abef694-4279-4d95-a631-60cfbefce2ec.png)

```We can use ncclient(python lib) for the NETCONF```

# RESTCONF

```
HTTPS XML/JSON port 443
```

![image](https://user-images.githubusercontent.com/69865283/215322497-69e86668-52ef-475a-bca3-a3bd6659c168.png)

[Cisco ref](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/168/b_168_programmability_cg/RESTCONF.pdf)

The HTTPS-based RESTCONF protocol (RFC 8040), is a stateless protocol that uses secure HTTP methods to provide CREATE, READ, UPDATE, and DELETE (CRUD) operations on a conceptual datastore containing YANG-defined data, which is compatible with a server that implements NETCONF datastores.

**From a capabilities standpoint, NETCONF and RESTCONF are similar. They both allow administrators to query information or modify settings using a client-server model.**

RESTCONF is different in a few key ways:

- RESTCONF is an HTTP-based protocol

- While NETCONF uses XML encoding only, RESTCONF supports both JSON and XML

- RESTCONF does not have a 'lock' concept like NETCONF does

RESTCONF gives us a RESTful HTTP interface that we can use to query and configure devices with NETCONF configuration datastores.

![image](https://user-images.githubusercontent.com/69865283/215322435-2789d048-6ce7-461e-bb6e-bc74585235f9.png)


![image](https://user-images.githubusercontent.com/69865283/215322907-af6a1690-9745-4f9d-970b-24df3db92978.png)

**NETCONF, RESTCONF, gNMI are the transport protocols(how we actually communicate with the device) to achieve our goal**


# YANG Suite

**Cisco YANG Suite provides a set of tools and plugins to learn, test, and adopt YANG programmable interfaces such as NETCONF, RESTCONF, gNMI and more.**

YANG Suite is a set of tools related to YANG models (RFC 6020, RFC 7950) and related technologies such as NETCONF (RFC 6241). It provides a modular infrastructure which various YANG application plugins can be used.

[Cisco docs](https://developer.cisco.com/docs/yangsuite/)

# Device Programmability

![image](https://user-images.githubusercontent.com/112541158/215308564-062d6afd-b5cd-451e-8444-4c06208da540.png)
