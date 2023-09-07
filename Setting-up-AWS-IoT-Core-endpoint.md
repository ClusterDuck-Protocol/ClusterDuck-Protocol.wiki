# Setting Up AWS IoT Core with ClusterDuck Protocol: A Step-By-Step Guide

This guide will help you set up AWS IoT Core to work with the ClusterDuck Protocol. It aims to provide a straightforward process for initializing AWS IoT Core, adding devices, and pushing data to external systems.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Setting Up an AWS Account](#setting-up-an-aws-account)
- [Configuring an AWS IoT Core Instance](#configuring-an-aws-iot-core-instance)
- [Creating Devices and Obtaining Certificates](#creating-devices-and-obtaining-certificates)
- [Using ClusterDuck Protocol's Papa Duck Example for AWS IoT Core](#using-clusterduck-protocols-papa-duck-example-for-aws-iot-core)
- [Applying Credentials](#applying-credentials)
- [Testing Data Upload to AWS IoT Core](#testing-data-upload-to-aws-iot-core)
- [Setting Up Rules to Push Data to External Systems](#setting-up-rules-to-push-data-to-external-systems)

---

## Prerequisites

- Basic knowledge of AWS and IoT concepts.
- Installed ClusterDuck Protocol on your IoT devices.

---

## Setting Up an AWS Account

1. Visit the [AWS Management Console](https://aws.amazon.com/console/). You can sign up for a free AWS account [here](https://aws.amazon.com/free/).


2. Click on **"Sign in to the Console"** if you already have an account or **"Create a new AWS account"** to set up a new account.
  

3. Follow the on-screen prompts to complete the account setup.
 



## Configuring an AWS IoT Core Instance

1. Log in to your AWS account.
  

2. Navigate to **Services** and select **IoT Core**.
      ![AWS Management Console](https://i.imgur.com/wC2tO2q.png)

3. Click on the **IoT Core** from the search bar to initialize a new IoT Core instance.

  
## Setup a device policy in IoT Core

1. Navigate to Policies in the left menu bar and create new policy 

2. Set a policy name and add the following 4 Effects
* Publish
* Receive
* Subscribe
* Connect

Add a `*` to all policy resources
  ![Policy](https://i.imgur.com/KbbybiK.png)


## Creating Devices and Obtaining Certificates

1. Navigate to things in the left menu bar

2. Click **"Create New Thing"** to add a new device.
   ![Create Device](https://i.imgur.com/DjFKi2W.png)

3. Create a new name for your Papa Duck
   ![Device Details](https://i.imgur.com/HLSSigh.png)

3. Attach your policy to your Thing
   ![Policy](https://i.imgur.com/12ls5eT.png)

4. During this process, you will also be prompted to download the required certificates; make sure to keep them in a safe place.
   ![Credntials Save](https://i.imgur.com/1ARdaVH.png)




## Using ClusterDuck Protocol's Papa Duck Example for AWS IoT Core

1. Clone or download the ClusterDuck Protocol repository from [GitHub](https://github.com/Call-for-Code/ClusterDuck-Protocol).

2. Open the **Papa Duck Example for AWS IoT Core** in Arduino IDE.
   




## Applying Credentials
1. Open **MQTT Test Client** inside your AWS IoT Core dashboard to retrieve your endpoint
   ![AWS Endpoint](https://i.imgur.com/xwmCTIs.png)

2. Make sure to put your endpoint in the `PapaDuck.h` file in the designated spot inside `char server[] = ORG "YOUR ENDPOINT";`

3. Give your PapaDuck a unique ID of 8 characters
  ![Input info](https://i.imgur.com/GIByYnz.png)

2. Replace the endpoint and the ThingID with the correct info in `secrets.h`

5. Open the ROOT CA 1, Public Key, and Private key in a code editor and copy and paste the contents in the designated spot in `secrets.h`
* Root CA 1 = Amazon Root CA 1
* Public Certificate = Device Certificate (Top one)
* Private Key = Private Key File




## Testing Data Upload to AWS IoT Core

1. Upload the modified Papa Duck Example to one of your Duck IoT devices using the Arduino IDE.

2. In the AWS IoT Core dashboard, navigate to **"Test"** to observe the data being uploaded. You need a MamaDuck to be on and streaming some data, try sending on a low interval to keep testing.

3. Ensure that the data is being transmitted successfully.

---

## Setting Up Rules to Push Data to External Systems

1. In the AWS IoT Core dashboard, go to **"Act"** > **"Rules"**.
   ![Go to Rules](image-link-here)

2. Click **"Create"** to set up a new rule.
   ![Create Rule](image-link-here)

3. Configure the rule to forward incoming data from your IoT device to an external system of your choice.
   ![Configure Rule](image-link-here)

4. Save the rule and test to confirm that data is being forwarded appropriately.
   ![Test Rule](image-link-here)



Congratulations, you've successfully set up AWS IoT Core to work with your ClusterDuck Protocol devices! For further assistance or more advanced configurations, you may refer to the official AWS IoT Core documentation.



