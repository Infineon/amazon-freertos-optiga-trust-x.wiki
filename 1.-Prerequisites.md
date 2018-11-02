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