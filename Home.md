Welcome to the pla-util wiki!

Technical details of power line adapter request and confirm messages, which are embedded within Ethernet packets, are provided in the pages describing the commands.
A few of the commands utilize the [HomePlug AV2 protocol](https://docbox.etsi.org/Reference/homeplug_av21/homeplug_av21_specification_final_public.pdf) (i.e., Ethertype = `0x88e1`).
Many of the commands utilize Broadcom's proprietary protocol (i.e., Ethertype = `0x8912`) for which there appears to be no publicly available documentation.

Some details of the proprietary protocol were discovered by using [Wireshark](https://www.wireshark.org/) to capture packets sent or received by `l2command.exe`, which is included in D-Link's [PLC Utility Lite](https://support.dlink.com/ProductInfo.aspx?m=DHP-701AV).
Additional clues were found in source code files on Github under the [asuswrt-merling.ng repository](https://github.com/RMerl/asuswrt-merlin.ng/tree/2e104e83cd16cfec2eb55aed10741d70b954f134/release/src-rt-5.02hnd/userspace/private/include/linux/homeplugctl_drv).

:information_source: **Note:** The correctness of the proprietary messages' technical details on this wiki cannot be guaranteed; technical details are subject to change without notice.
