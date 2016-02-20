Welcome to the OracleVM wiki!


Hello Oracle folks,

It's been quite long times since I was working on generating report of running VMs on Oracle VM virtualized environment. This is must if you are engaged in hosting business and/or if you are working in a service industry.
All the open-source cloud platforms or other cloud platforms such as AWS, MS Azzure, Oracle Private cloud comes with a built in orchestration mechanism (ceilometer in OpenStack) that helps you to generate the reports.
 
But for those especially doing their business in Oracles way, they must definitely running their infrastructure 
on Oracle stack. However This page is dedicated to those who opted to run their business not completely on Oracle stack and don't have Oracle Enterprise manager to manage their infrastructure.

In our case we are yet to migrate our complete infrastructure to Oracle's stack. Currently we have several thousands of VMs running on Oracle VM and we are yet to integrate our Oracle VM with Oracle Enterprise Manager. It is in our road map.

To gather information of each running on several hundred of physical server from several VM manager is quite diffucult. We have ovm utils available to get this infomation. But what if your customer want this details on daily/weekly/monthly basis. You can write some scripts and schedule some cron job and use sendmail to send this mail to customer.

Below are the simple scripts that can be executed on individual OVM manager host to get this details in the spreadheet.





      ./ovm_servercontrol -u admin -p ****** -h localhost -c list./ovm_servercontrol -u admin -p ***** -h localhost -c list | grep -i Server | awk '{print $3}' | sed "s/'//g" | sed 1d > /tmp/Automated/SERVER_LIST.txt; cat /tmp/Automated/SERVER_LIST.txt | cat /tmp/Automated/SERVER_LIST.txt | while read a b; do ./ovm_servercontrol -u admin -p ****** -h localhost -s $a -c info; done | grep Name | awk '{print $3}'| sed "s/'//g" > /tmp/Automated/SERVER_LIST.txt; cat /tmp/Automated/SERVER_LIST.txt | while read in; do ./ovm_vmcontrol  -u admin -p ****** -h localhost -v "$in" -c info; done | egrep -i "Virtual Machine|ID|Status|Memory|Uptime|Server|Pool|HA Mode|VCPU|Type|OS" | sed "s/'//g" > /tmp/Automated/Virtualmachines_DETAILS.txt


This script dumps the details of the VMs, it's state, memory allocated etc to a text file called Virtualmachines_DETAILS.txt.

Now below is the script that reformats the detailed dumped imto file Virtualmachines_DETAILS.txt and you can redirect that output to csv file.


     ./invgen.sh
     !/bin/bash
     {
     awk -F: 'BEGIN{ sl="Virtual Machine"}
              $1~sl && head == 1 { head=0; exit 0}
              $1~sl && head == 0 { head=1; }
              head == 1 {
                  gsub(/^[ \t]+/,"",$1);   # remove leading  spaces
                  gsub(/[ \t]+$/,"",$1);   # remove trailing spaces
                  printf( "%s\t", $1)
              }
              ' /tmp/Automated/Virtualmachines_DETAILS.txt
     #echo
     awk -F: 'BEGIN { sl="Virtual Machine"}
              $1~sl { printf( "%s\n", "") }
              {
                  gsub(/^[ \t]+/,"",$2);   # remove leading  spaces
                  gsub(/[ \t]+$/,"",$2);   # remove trailing spaces
                  printf( "%s\t", $2)
              }
              ' /tmp/Automated/Virtualmachines_DETAILS.txt
     echo
     } | column -t -s "$(printf '%b' '\t')"


This will generate a csv file in the below format.

    [root@ovmm329 ~]# ./inventory.sh 
    Virtual Machine  ID                                Status   Memory  Uptime         Server           Pool         HA Mode    VCPU  Type     OS
    OL6U5            0004fb00000600003da8ce6948c441bb  Running  65536   17835 Minutes  MyOVS1.vmorld.com  HA-POOL      false    16    Xen PVM  Oracle Linux 6
    OL6U6            0004fb00000600003da8ce6948c441bc  Running  65536   17565 Minutes  MyOVS2.vmorld.com  NON-HA-POOL  false    16    Xen PVM  Oracle Linux 6
    OL6U7            0004fb00000600003da8ce6948c441bd  Running  65536   17835 Minutes  MyOVS1.vmorld.com  HA-POOL      false    16    Xen PVM  Oracle Linux 6
    OL6U6            0004fb00000600003da8ce6948c441bc  Running  65536   17565 Minutes  MyOVS2.vmorld.com  NON-HA-POOL  false    16    Xen PVM  Oracle Linux 6
    OL6U7            0004fb00000600003da8ce6948c441bd  Running  65536   17835 Minutes  MyOVS1.vmorld.com  HA-POOL      false    16    Xen PVM  Oracle Linux 6

Hope this will help you in some or other way. We are working on some other script to generate the storage space allocated to each VM. Will keep this wiki updated.

-Darshan