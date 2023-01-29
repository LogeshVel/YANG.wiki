**Model Driven Programmability**

# YANG

YANG is a **data modeling language**. The YANG model defines a hierarchical data structure, which can be used for operations based on network configuration management protocols (such as NETCONF/RESTCONF). The operations include configuration, status data, remote procedure calls (RPCs), and notifications.

A module defines a single data model. However, a module can reference definitions in other modules and submodules by using the import statement to import external modules or the include statement to include one or more submodules. Additionally, a module can augment another data model by using the augment statement to define the placement of the new nodes in the data model hierarchy and the when statement to define the conditions under which the new nodes are valid. A module uses the feature statement to specify parts of a module that are conditional and the deviation statement to specify where the device’s implementation might deviate from the original definition.

![image](https://user-images.githubusercontent.com/69865283/215320645-1f017697-5292-4d9c-a6b1-579514243650.png)

## Standard model

```Standard model are those developed to be used on any vendor devices.```

The below is the yang model for the network device interfaces developed by the ietf groups(standard model) using the yang language.

![image](https://user-images.githubusercontent.com/69865283/215320800-f9ac44da-4e5c-49a1-b651-6842d618acc6.png)


## Native models

```Native models are those developed by the specific vendors (cisco, juniper,..) for their devices.```

The below is the yang model specific to the Cisco IOS-XE devices interfaces

![image](https://user-images.githubusercontent.com/69865283/215321020-49308a66-ffde-49d0-9a65-830485fd70cc.png)

In this [Github page](https://github.com/YangModels/yang), the standard and native yang models are centrally organized.

# pyang




# Device Programmability

![image](https://user-images.githubusercontent.com/112541158/215308564-062d6afd-b5cd-451e-8444-4c06208da540.png)
