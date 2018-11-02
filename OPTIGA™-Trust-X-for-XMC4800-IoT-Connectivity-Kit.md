**Important notice:**
The following example demonstrates a security extension for the standard Infineon XMC4800 IoT Connectivity Kit. You can get your additional hardware to try out zero-touch provisioning with OPTIGA™ Trust X separately from the Kit.

<a name="top"></a>

[tocstart]: # (toc start)

  * [Hardware](#hardware)
  * [Setup overview](#setup_overview)
  * [Prerequisites](#prerequisites)
      * [AWS Account and Permissions](#aws_account)
          * [To attach the AmazonFreeRTOSFullAccess policy to your IAM user](#attach_policy_1)
          * [To attach the AWSIoTFullAccess policy to your IAM user](#attach_policy_2)
      * [Registering Your MCU Board with AWS IoT](#register_board)
          * [To create an AWS IoT policy](#create_policy)
          * [To create an IoT thing](#create_thing)
  * [Getting Started with the Infineon XMC4800 IoT Connectivity Kit and OPTIGA™ Trust X](#get_started)
      * [Setting Up Your Environment](#setup_env)
          * [Install DAVE](#install_dave) 
          * [Install Segger J-Link Drivers](#install_jlink) 
          * [Set Up a Serial Connection](#setup_serial_conn)
      * [Download and Configure Amazon FreeRTOS](#download_project)
      * [Configure Your Project](#config_project)
          * [Configure Your AWS IoT endpoint](#config_aws)
          * [Configure Your Wi-Fi](#config_wifi)
      * [Build and Run Amazon FreeRTOS Samples](#buildrun_the_demo)
          * [Import the Amazon FreeRTOS Sample Code into DAVE](#import_the_demo)
          * [Run the FreeRTOS Demo](#run_the_demo)

[tocend]: # (toc end)

<a name="hardware"></a>
# Hardware
1. Infineon XMC4800 IoT Connectivity [Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc48_iot_aws_wifi/?redirId=67733)
2. Infineon OPTIGA™ Trust X [Shield2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-security-optiga-x/)
3. Infineon My IoT [adapter](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/)

<a name="setup_overview"></a>
# Setup overview
![AWS Trust X Setup](https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_aws_trustx.png)

<a name="prerequisites"></a>
# Prerequisites
This and following instructions are standard "[Getting Started with Amazon FreeRTOS](https://docs.aws.amazon.com/de_de/freertos/latest/userguide/freertos-prereqs.html)" with some minor modifications mainly related to certificate provisioning.

To follow along with this tutorial, you need an AWS account, an IAM user with permission to access AWS IoT and Amazon FreeRTOS, and one of the supported hardware platforms.

[Top](#top)
<a name="aws_account"></a>
## AWS Account and Permissions
To create an AWS account, see [Create and Activate an AWS Account](https://aws.amazon.com/premiumsupport/knowledge-center/).

To add an IAM user to your AWS account, see IAM User Guide. To grant your IAM user account access to AWS IoT and Amazon FreeRTOS, attach the following IAM policies to your IAM user account:

* AmazonFreeRTOSFullAccess
* AWSIoTFullAccess

<a name="attach_policy_1"></a>
### To attach the AmazonFreeRTOSFullAccess policy to your IAM user
1. Browse to the [IAM console](https://console.aws.amazon.com/iam/home), and from the navigation pane, choose **Users**.
1. Enter your user name in the search text box, and then choose it from the list.
1. Choose **Add permissions**.
1. Choose **Attach existing policies directly**.
1. In the search box, enter **AmazonFreeRTOSFullAccess**, choose it from the list, and then choose **Next: Review**.
1. Choose **Add permissions**.

<a name="attach_policy_2"></a>
### To attach the AWSIoTFullAccess policy to your IAM user
1. Browse to the [IAM console](https://console.aws.amazon.com/iam/home), and from the navigation pane, choose **Users**.
1. Enter your user name in the search text box, and then choose it from the list.
1. Choose **Add permissions**.
1. Choose **Attach existing policies directly**.
1. In the search box, enter **AWSIoTFullAccess**, choose it from the list, and then choose **Next: Review**.
1. Choose **Add permissions**.

For more information about IAM and user accounts, see [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/).
For more information about policies, see [IAM Permissions and Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_access-management.html).

[Top](#top)
<a name="register_board"></a>
## Registering Your MCU Board with AWS IoT
You must register your MCU board so it can communicate with AWS IoT. To register your device, you must create:
* An IoT thing.<br/>An IoT thing allows you to manage your devices in AWS IoT.
* A private key and X.509 certificate.<br/>The private key and certificate allow your device to authenticate with AWS IoT.
* An AWS IoT policy.<br/>The AWS IoT policy grants your device permissions to access AWS IoT resources.

<a name="create_policy"></a>
### To create an AWS IoT policy
1. To create an IAM policy, you need to know your AWS Region and AWS account number.<br/><br/>
To find your AWS account number, in the upper-right corner of the AWS Management Console, choose My Account. Your account ID is displayed under Account Settings. <br/><br/>
To find the AWS Region for your AWS account, open a command prompt window and enter the following command:
```console
AWS IoT describe-endpoint
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The output should look like this:
```console
{
    "endpointAddress": "xxxxxxxxxxxxxx.iot.us-west-2.amazonaws.com"
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In this example, the region is us-west-2.

2. Browse to the [AWS IoT console](https://console.aws.amazon.com/iotv2/).<br/>
3. In the navigation pane, choose **Secure**, choose **Policies**, and then choose **Create**.<br/>
4. Enter a name to identify your policy.<br/>
5. In the **Add statements** section, choose **Advanced mode**. Copy and paste the following JSON into the policy editor window. Replace _aws-region_ and _aws-account_ with your region and account ID.<br/>

```python
{
    "Version": "2012-10-17",
    "Statement": [
    {
        "Effect": "Allow",
        "Action": "iot:Connect",
        "Resource":"arn:aws:iot:<aws-region>:<aws-account-id>:*"
	}, 
    {
        "Effect": "Allow",
        "Action": "iot:Publish",
        "Resource": "arn:aws:iot:<aws-region>:<aws-account-id>:*"
    },
    {
         "Effect": "Allow",
         "Action": "iot:Subscribe",
         "Resource": "arn:aws:iot:<aws-region>>:<aws-account-id>:*"
    },
    {
         "Effect": "Allow",
         "Action": "iot:Receive",
         "Resource": "arn:aws:iot:<aws-region>:<aws-account-id>:*"
    }
    ]
}
```
This policy grants the following permissions:<br/>
_iot:Connect_<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grants your device the permission to connect to the AWS IoT message broker.<br/><br/>
_iot:Publish_<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grants your device the permission to publish an MQTT message on the freertos/demos/echo MQTT topic.<br/><br/>
_iot:Subscribe_<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grants your device the permission to subscribe to the freertos/demos/echo MQTT topic filter.<br/><br/>
_iot:Receive_<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grants your device the permission to receive messages from the AWS IoT message broker.<br/><br/>
6. Choose **Create**.

<a name="create_thing"></a>
### To create an IoT thing.
1. Browse to the [AWS IoT console](https://console.aws.amazon.com/iotv2/).
2. In the navigation pane, choose **Manage**, and then choose **Things**.
2. If you do not have any IoT things registered in your account, the **You don't have any things yet** page is displayed. If you see this page, choose **Register a thing**. Otherwise, choose **Create**.
2. On the **Creating AWS IoT things** page, choose **Create a single thing**.
2. On the **Add your device to the thing registry** page, enter a name for your thing, and then choose **Next**.
2. On the **Add a certificate for your thing** page, under **Skip certificate and create thing*, choose **Create thing without certificate** (you will attach your certificate fron the security element at the later stage).

[Top](#top)
<a name="get_started"></a>
# Getting Started with the Infineon XMC4800 IoT Connectivity Kit and OPTIGA™ Trust X
Before you begin, see Prerequisites to this guide

If you want to open a serial connection with the board to view logging and debugging information, you need a 3.3V USB/Serial converter, in addition to the XMC4800 IoT Connectivity Kit. The CP2104 is a common USB/Serial converter that is widely available in boards such as Adafruit's [CP2104 Friend](https://www.adafruit.com/product/3309).

<a name="setup_env"></a>
## Setting Up Your Environment
Amazon FreeRTOS uses Infineon's DAVE development environment to program the XMC4800. Before you begin, you need to download and install DAVE and some J-Link drivers to communicate with the on-board debugger.

[Top](#top)
<a name="install_dave"></a>
### Install DAVE
1. Go to Infineon's [DAVE software download](https://infineoncommunity.com/dave-download_ID645) page.
2. Choose the DAVE package for your operating system and submit your registration information. After registering with Infineon, you should receive a confirmation email with a link to download a .zip file.
3. Download the DAVE package .zip file (DAVE_version_os_date.zip), and unzip it to the location where you want to install DAVE (for example, C:\DAVE4). <br/>
**Note:** Some Windows users have reported problems using Windows Explorer to unzip the file. We recommend that you use a third-party program such as 7-Zip.
4. To launch DAVE, run the executable file found in the unzipped DAVE\__version\_os\_date_.zip folder.

For more information, see the [DAVE Quick Start Guide](https://www.infineon.com/dgdl/Infineon-DAVE_Quick_Start-GS-v02_00-EN.pdf).

[Top](#top)
<a name="install_jlink"></a>
### Install Segger J-Link Drivers
To communicate with the XMC4800 Relax EtherCAT board's on-board debugging probe, you need the drivers included in the J-Link Software and Documentation pack. You can download the J-Link Software and Documentation pack from Segger's [J-Link software download](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack) page.

[Top](#top)
<a name="setup_serial_conn"></a>
### Set Up a Serial Connection
Setting up a serial connection is optional, but recommended. A serial connection allows your board to send logging and debugging information in a form that you can view on your development machine.

The XMC4800 demo application uses a UART serial connection on pins P0.0 and P0.1, which are labeled on the XMC4800 Relax EtherCAT board's silkscreen. To set up a serial connection:

1. Connect the pin labeled “RX<P0.0” to your USB/Serial converter's “TX” pin.
2. Connect the pin labeled “TX>P0.1” to your USB/Serial converter's “RX” pin.
3. Connect your serial converter's Ground pin to one of the pins labeled “GND” on your board. The devices must share a common ground.

Power is supplied from the USB debugging port, so do not connect your serial adapter's positive voltage pin to the board.<br/>
**Note:** Some serial cables use a 5V signaling level. The XMC4800 board and the Wi-Fi Click module require a 3.3V. Do not use the board's IOREF jumper to change the board's signals to 5V.

With the cable connected, you can open a serial connection on a terminal emulator such as GNU Screen. The baud rate is set to 115200 by default with 8 data bits, no parity, and 1 stop bit.

[Top](#top)
<a name="download_project"></a>
## Download and Configure Amazon FreeRTOS
After you set up your environment, you can download Amazon FreeRTOS.
Download latest stable release which includes support for OPTIGA™ Trust X security chip from Infineon's github repository: https://github.com/Infineon/amazon-freertos-optiga-trust-x
You can download the code by cloning the repository with the [Git GUI](https://gitforwindows.org/)
```console
foo@bar:~$ git clone https://github.com/Infineon/amazon-freertos-optiga-trust-x
```

**Note**: The maximum length of a file path on Microsoft Windows is 260 characters. The longest path in the Amazon FreeRTOS is 122 characters. To accommodate the files in the Amazon FreeRTOS projects, make sure the path to the AmazonFreeRTOS directory is fewer than 98 characters long. For example, C:\Users\Username\Dev\AmazonFreeRTOS works, but C:\Users\Username\Documents\Development\Projects\AmazonFreeRTOS causes build failures.

[Top](#top)
<a name="config_project"></a>
## Configure Your Project
To run the demo, you must configure your project to work with AWS IoT and a Wi-Fi network.

<a name="config_aws"></a>
### Configure Your AWS IoT endpoint
1. Browse to the [AWS IoT console](https://console.aws.amazon.com/iotv2/).
1. In the navigation pane, choose **Settings**.
1. Copy your AWS IoT endpoint from the **Endpoint** text box. It should look like _**\<1234567890123\>**-ats.iot.**\<us-east-1\>**.amazonaws.com._
1. Open _aws\_demos\application\_code\common\_demos\include\aws\_clientcredential.h_ in your IDE.
1. Set **clientcredentialMQTT_BROKER_ENDPOINT** to your AWS IoT endpoint.

<a name="config_wifi"></a>
### Configure Your Wi-Fi
1. Open the same aws_clientcredential.h file.
2. Specify values for the following #define constants:<br/>
**clientcredentialMQTT_BROKER_ENDPOINT**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Your AWS IoT endpoint_<br/>
**clientcredentialIOT_THING_NAME**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_The AWS IoT thing for your board_<br/>
**clientcredentialWIFI_SSID**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_The SSID for your Wi-Fi network_<br/>
**clientcredentialWIFI_PASSWORD**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_The password for your Wi-Fi network_<br/>
**clientcredentialWIFI_SECURITY**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_The security type of your Wi-Fi network._<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Valid security types are:
      * eWiFiSecurityOpen (Open, no security)
      * eWiFiSecurityWEP (WEP security)
      * eWiFiSecurityWPA (WPA security)
      * eWiFiSecurityWPA2 (WPA2 security)

### Your AWS IoT credentials
In the original AWS FreeRTOS documentation a user needs to generate it's own private-public key pair per device, whereas the current example uses private-public keypair pre-provisioned in the security controller, as well as a corresponding X.509 certificate. The code from this example read the certificate out of the chip and uses this credential to initialize mbedTLS. mbedTLS requires for a successful initialization to populate corresponding to the certificate private key, however OPTIGA™ Trust X doesn't allow to extract a private key--all private key related functions are performed on chip--thus this example uses a dummy EC key to let mbedTLS start without errors.

[Top](#top)
<a name="buildrun_the_demo"></a>
## Build and Run Amazon FreeRTOS Samples
<a name="import_the_demo"></a>
### Import the Amazon FreeRTOS Sample Code into DAVE
1. Start DAVE.
2. In DAVE, choose **File**, **Import**. In the **Import** window, expand the **Infineon** folder, choose **DAVE Project**, and then choose **Next**.
![Dave project import](https://docs.aws.amazon.com/de_de/freertos/latest/userguide/images/startdave1.png)
3. In the **Import DAVE Projects** window, choose **Select Root Directory**, choose **Browse**, and then choose the XMC4800 demo project.<br/>
In the directory where you cloned your Amazon FreeRTOS, the demo project is located in demos/infineon/xmc4800_iotkit_trustx/dave.
![Dave project import 2](https://docs.aws.amazon.com/de_de/freertos/latest/userguide/images/startdave2.png)
4. Choose **Finish**. <br/>
The _aws\_demos_ project should be imported into your workspace and activated.
5. From the **Project** menu, choose **Build Active Project**.<br/>
Make sure that the project builds without errors.

<a name="run_the_demo"></a>
### Run the FreeRTOS Demo

After you have configured your project, you are ready to run the demo project on your board.
1. Use a USB cable to connect your XMC4800 IoT Connectivity Kit to your computer. The board has two microUSB connectors. Use the one labeled “X101”, where Debug appears next to it on the board's silkscreen.
2. From the **Project** menu, choose **Rebuild Active Project** to rebuild _aws\_demos_ and ensure that your configuration changes are picked up.
3. Sign in to the AWS IoT console.
4. In the navigation pane, choose Test to open the MQTT client.
5. In **Subscription topic**, enter **freertos/demos/echo**, and then choose **Subscribe to topic**.
6. From **Project Explorer**, right-click _aws\_demos_, choose **Debug As**, and then choose **DAVE C/C++ Application**.
7. Double-click **GDB SEGGER J-Link Debugging** to create a debug confirmation. Choose **Debug**.
8. When the debugger stops at the breakpoint in main(), from the **Run** menu, choose **Resume**.

In the AWS IoT console, the MQTT client from steps 4-5 should display the MQTT messages sent by your device.