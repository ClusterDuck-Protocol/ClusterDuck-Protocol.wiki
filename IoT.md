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

  



## Creating Devices and Obtaining Certificates

1. Navigate to things in the left menu bar

2. Click **"Create New Thing"** to add a new device.
   ![Create Device](https://i.imgur.com/DjFKi2W.png)

3. Create a new name for your Papa Duck
   ![Device Details](https://i.imgur.com/HLSSigh.png)

4. During this process, you will also be prompted to download the required certificates; make sure to keep them in a safe place.
   ![Credntials Save](https://i.imgur.com/1ARdaVH.png)



## Using ClusterDuck Protocol's Papa Duck Example for AWS IoT Core

1. Clone or download the ClusterDuck Protocol repository from GitHub.
   ![GitHub Repository](image-link-here)

2. Open the **Papa Duck Example for AWS IoT Core** in Arduino IDE.
   ![Open Papa Duck in Arduino IDE](image-link-here)

3. Read the example code to understand how it interacts with AWS IoT Core.
   ![Read Example Code](image-link-here)



## Applying Credentials

1. Open the Papa Duck Example code in Arduino IDE.
   ![Open Code in Arduino IDE](image-link-here)

2. Replace the placeholders for the AWS IoT Core certificates with the certificates you downloaded earlier.
   ![Replace Placeholders](image-link-here)



## Testing Data Upload to AWS IoT Core

1. Upload the modified Papa Duck Example to one of your Duck IoT devices using the Arduino IDE.
   ![Upload via Arduino IDE](image-link-here)

2. In the AWS IoT Core dashboard, navigate to **"Test"** to observe the data being uploaded.
   ![Navigate to Test](image-link-here)

3. Ensure that the data is being transmitted successfully.
   ![Data Transmission](image-link-here)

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



