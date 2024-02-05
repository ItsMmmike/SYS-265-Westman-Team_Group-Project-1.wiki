## Adding Requisitions and Nodes

> Prerequisites: Any nodes you add have to have an SNMP agent installed on them otherwise they will not be able to send SNMP information to the network monitor

### Requisitions

After the initial setup and familiarization with OpenNMS, you will want to be able to add nodes on your network to be able to monitor them. In order to do this, start by adding a Requisition under which to put your devices, such as "SYS-265." Do this under the settings in the upper right hand corner of the page (you may need to adjust the size of the page to 90% to be able to see this button in the first place), then "Manage Provisioning Requisitions" and "Add Requisition"

![image](https://github.com/ItsMmmike/SYS-265-Westman-Team_Group-Project-1/assets/122904467/ea7c7703-16e8-4447-a307-f3334a958e7c)
> The settings and plus buttons

![image](https://github.com/ItsMmmike/SYS-265-Westman-Team_Group-Project-1/assets/122904467/71745df3-6d85-46c3-8439-7c3e9a76c673)
> The settings page

![image](https://github.com/ItsMmmike/SYS-265-Westman-Team_Group-Project-1/assets/122904467/d13f1abf-59ac-4e26-8063-263789d8cb8f)
> Requisitions page

### Nodes

Now, you can add a node by clicking the plus sign in the upper right hand corner of the dashboard (you may need to adjust the size of the page to 90% to be able to see this button in the first place)

At this point you can add a node. Fill in the Requisition that you just made, along with the IP address of the node, and the name you want it to go by (like firewall01). Make sure to add in the community string in the community string box so that it uses SNMP to send data.

![image](https://github.com/ItsMmmike/SYS-265-Westman-Team_Group-Project-1/assets/122904467/39c9574a-9466-46f1-9ae9-fc37d18256bd)

You will be able to view specific node information by selecting "Info">"Nodes">The name of the node you want

![image](https://github.com/ItsMmmike/SYS-265-Westman-Team_Group-Project-1/assets/122904467/384f207e-415b-4628-a979-973bdf72476a)
