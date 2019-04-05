![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)
### The following example demonstrates a security extension for the generic STM32L4 Discovery kit IoT node. You might want to try at first the original [Getting Started guide](https://docs.aws.amazon.com/freertos/latest/userguide/getting_started_st.html)
![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

[tocstart]: # (toc start)

  * [Hardware](#hardware)
  * [Getting Started with a STM32L4 Discovery kit IoT](#get_started)
      * [Setting Up Your Environment](#setup_env)
          * [Install System Workbench for STM32](#install_ar) 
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
The security extension for a generic STM32L4 Discovery kit IoT comprises 3 parts
1. STM32L4 Discovery kit IoT ([Order](https://devices.amazonaws.com/detail/a3G0L00000AANsWUAX/STM32L4-Discovery-Kit-IoT-Node))
2. Infineon My IoT Adapter Board ([Order](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/))
3. Infineon OPTIGA™ Trust X Shield2Go ([Order](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-security-optiga-x/))
4. Embedded Linux machine with exposed GPIOs; e.g Raspberry Pi. It is required to register your OPTIGA™ Trust X security chip at your AWS IoT instance

All three first components together depicted below
![Kit](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_stmiot.jpg)

<a name="get_started"></a>
# Getting Started with the Infineon XMC4800 IoT Connectivity Kit and OPTIGA™ Trust X

![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **Before you begin, see [Prerequisites](https://github.com/Infineon/amazon-freertos-optiga-trust-x/wiki/1.-Prerequisites) to this guide** ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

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
2. In the navigation pane, choose **Settings**.
3. Copy your AWS IoT endpoint from the **Endpoint** text box. It should look like _**\<1234567890123\>**-ats.iot.**\<us-east-1\>**.amazonaws.com._
4. Open _aws\_demos\application\_code\common\_demos\include\aws\_clientcredential.h_ in your IDE (refer to the [Import the Amazon FreeRTOS Sample Code into DAVE](#import_the_demo) section).
5. Set **clientcredentialMQTT_BROKER_ENDPOINT** to your AWS IoT endpoint.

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
## Build and Run the Amazon FreeRTOS Demo Project
<a name="import_the_demo"></a>
### Import the Amazon FreeRTOS Sample Code into DAVE
1. Open the STM32 System Workbench and enter a name for a new workspace.
2. From the **File **menu, choose **Import**. Expand **General**, choose **Existing Projects into Workspace**, and then choose **Next**.
3. In **Select Root Directory**, enter <BASE_FOLDER>\\demos\\st\\stm32l475_discovery\\ac6.
4. The project `aws_demos` should be selected by default.
5. Choose **Finish **to import the project into STM32 System Workbench.
6. From the **Project** menu, choose **Build All**. Confirm the project compiles without any errors or warnings.

<a name="run_the_demo"></a>
### Run the FreeRTOS Demo

1. Use a USB cable to connect your STMicroelectronics STM32L4 Discovery Kit IoT Node to your computer.
2. Rebuild your project.
3. From **Project Explorer**, right-click `aws_demos`, choose **Debug As**, and then choose **Ac6 STM32 C/C++ Application**.
    * If a debug error occurs the first time a debug session is launched, follow these steps:
        * In STM32 System Workbench, from the **Run **menu, choose **Debug Configurations**.
        * Choose **aws_demos Debug**. (You might need to expand **Ac6 STM32 Debugging**.)
        * Choose the **Debugger **tab.
        * In **Configuration Script**, choose **Show Generator Options**.
        * In **Mode Setup**, set **Reset Mode** to **Software System Reset**. Choose **Apply**, and then choose **Debug**.
4. When the debugger stops at the breakpoint in main(), from the Run menu, choose Resume.

You can use the MQTT client in the AWS IoT console to monitor the messages that your device sends to the AWS Cloud.

<a name="test_the_demo"></a>
### To subscribe to the MQTT topic with the AWS IoT MQTT client

* Sign in to the [AWS IoT console](https://console.aws.amazon.com/iotv2/).
* In the navigation pane, choose **Test** to open the MQTT client.
* In **Subscription topic**, enter **freertos/demos/echo**, and then choose **Subscribe to topic**.

[Top](#top)