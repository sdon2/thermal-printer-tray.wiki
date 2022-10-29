### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)
* [Windows](setting-up-a-raw-printer-in-windows) | [Mac](setting-up-a-raw-printer-in-osx) | **Linux**

This tutorial is for raw printers _only_. If unsure please see [What is Raw Printing?](what-is-raw-printing)

### Background
These steps will allow a USB, Network, Serial or Parallel attached printer to receive raw commands through Java on Ubuntu Linux.

### Steps

1. Open **System Settings > Printers**

    ![image](https://cloud.githubusercontent.com/assets/12505463/7784990/d323b306-0149-11e5-99bf-67fbe120a276.png)

1. Click **+Add**
1. Set up the printer/port settings:

   #### For USB Printer:
   **Devices:** Enter URI

   **Enter Device URI:** usb://Zebra/LP2844 (example)

     *Get this port by issuing the command* ``lpinfo -v |grep usb:``

     > **Note:** You don't need the "? location=1a200000" information.

   #### For Network Printer:
   **Devices:** AppSocket/HP JetDirect

   **Host:** 192.168.254.254 (example)

   **Port:** 9100

   The Host IP address may be configured to use a different address, which is outside of the scope of this tutorial.  If AppSocket is not listed, close and relaunch the Wizard and it should appear.

   #### For Serial Printer
   **Devices:** Enter URI

   **Enter Device URI:** serial:/dev/ttyS0 (or serial:/dev/ttyUSB0, etc)

   *For USB serial, issue the command* ``dmesg |grep tty``

   **Insufficient permissions fix:** This command grants the logged in user write permission to all serial ports:

   ``sudo usermod -a -G dialout $USER;``

   >**Note:** 12.04 users may also need to remove [ModeManager] (https://bugs.launchpad.net/ubuntu/+source/linux/+bug/662881) due to a specific bug, ttylUSB devices don't seem writable by CUPS, so try ``printToFile('/dev/ttyUSB0');`` instead.

1. Click **Forward**
1. **Driver:** Select printer from Database > Generic > **Forward**
1. **Models:** Raw Queue

   **Drivers:** Generic Raw Queue > **Forward**

    ![image](https://cloud.githubusercontent.com/assets/12505463/7791063/32841444-0267-11e5-9bd6-edb0bf938ab7.png)

    > **Note:** Some print drivers, such as Zebra ZDesigner or CUPS Zebra driver have dual-mode drivers capable of accepting Raw commands as well as PostScript commands.  If Raw printing works with the vendor supplied driver, chose that over the Generic/Raw driver.

1. **Printer Name:** (ie: zebra)

   **Description:** Raw Zebra Printer

   **Location:** Ubuntu PC

You may now print to your printer.

   > **Note:** If you receive a message "Printer 'zebra' not found", completely close and restart your web browser so that Java can see the newly added printer.

***

To learn how to print from a webpage continue to:
 * [2.0 Getting Started](2.0-Getting-Started)