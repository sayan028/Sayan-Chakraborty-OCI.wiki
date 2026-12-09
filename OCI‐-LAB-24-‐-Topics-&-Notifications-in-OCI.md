## 1. Introduction to OCI Notifications

Oracle Cloud Infrastructure (OCI) Notifications is a messaging service that follows the **Publish-Subscribe (Pub/Sub)** communication model. It enables users to distribute alerts, updates, and other information related to cloud resources to registered subscribers.

With the help of Notifications, messages can be delivered through supported communication channels such as email and SMS. It can also integrate with OCI Alarms, Events Rules, custom HTTPS endpoints, and OCI Functions to support automated notification workflows.

Users can also publish messages directly to a topic.

In simple terms, OCI Notifications provides a mechanism for creating communication channels through which messages are distributed using **Topics and Subscriptions**.

## 2. Accessing the Notifications Service

To open the Notifications service, follow the navigation path below:

**Navigation:**

```text
OCI Console
   → Navigation Menu
   → Developer Services
   → Application Integration
   → Notifications
```
<img width="1919" height="871" alt="image" src="https://github.com/user-attachments/assets/b21a1609-7419-4cb2-9fb5-02e262154db4" />

After opening the Notifications page, you will find the sections used to manage Topics and Subscriptions.

## 3. Topics

A **Topic** is a logical communication channel through which messages are delivered to associated subscriptions.

A topic can be connected to multiple subscriptions, allowing the same published message to reach different destinations. It is also possible to create a topic before adding any subscriptions.

For example, a topic can be created for receiving cloud resource alerts, and different email addresses or other supported endpoints can be connected to it.

### 3.1 Creating a Topic

Follow the steps below to create a new topic in OCI.

**Step 1: Open the Topics Section**

1. Navigate to the OCI Notifications service.
2. Locate the Topics section.
3. Click on **Create Topic**.

<img width="1652" height="677" alt="image" src="https://github.com/user-attachments/assets/bce47947-103a-485c-886b-3dc6291c6459" />

**Step 2: Provide Topic Information**

On the Create Topic page, enter the required details:

- **Topic Name:** Provide a suitable name to identify the topic.
- **Description:** Enter a short explanation of the purpose of the topic.

Choose a meaningful name so that the topic can be easily identified later.

<img width="1036" height="347" alt="image" src="https://github.com/user-attachments/assets/8ec3721a-aace-4ee7-aa5a-3b8a4936d9de" />

**Step 3: Select the Compartment**

Choose the compartment in which the topic should be created.

It is recommended to select a compartment where the administrators or users responsible for managing the topic already have the necessary access permissions.

<img width="1120" height="297" alt="image" src="https://github.com/user-attachments/assets/cd1bb165-28bd-4776-8a70-7f9c4497e9f3" />

**Step 4: Complete Topic Creation**

After entering the topic details and selecting the compartment, review the information and click the **Create** button available at the bottom-right corner of the page.

<img width="417" height="91" alt="image" src="https://github.com/user-attachments/assets/181af3ea-7a07-4d34-8817-8c941c3606cc" />

Once the process is completed, the newly created topic will be available in the Topics list.

<img width="1621" height="361" alt="image" src="https://github.com/user-attachments/assets/72026310-6a82-4b70-9d5b-108edb56098c" />

## 4. Subscriptions

A **Subscription** represents the destination connected to a topic where published messages are delivered.

Whenever a message is sent to a topic, OCI Notifications forwards it to the subscriptions associated with that topic.

A topic can have multiple subscriptions, allowing notifications to be distributed to different supported endpoints.

### 4.1 Creating a Subscription

After creating a topic, the next step is to configure a subscription.

**Step 1: Open the Subscriptions Section**

1. Return to the Notifications service page.
2. Locate the Subscriptions section.
3. Click on **Create Subscription**.

<img width="1451" height="522" alt="image" src="https://github.com/user-attachments/assets/81458cd6-4581-46ca-849c-1989621f7f7f" />

**Step 2: Select the Subscription Topic**

On the Create Subscription page, choose the topic that you created earlier.

This selection connects the subscription to the required communication channel.

<img width="992" height="267" alt="image" src="https://github.com/user-attachments/assets/5094326d-677f-4490-831d-299fe56f8787" />

**Step 3: Choose the Protocol and Enter Details**

Select the required subscription protocol from the available options.

Provide the endpoint information according to the selected protocol.

For example, if you choose Email, enter the email address where you want to receive notifications.

Make sure the endpoint information is correct before proceeding.

<img width="1111" height="227" alt="image" src="https://github.com/user-attachments/assets/a6a0ac19-db0c-4085-9621-e03fea33a059" />

**Step 4: Create the Subscription**

After selecting the topic and providing the required subscription details, click the **Create** button at the bottom-right corner.

OCI will create the subscription and return you to the Subscriptions page.

<img width="421" height="83" alt="image" src="https://github.com/user-attachments/assets/e4876df5-4636-4c59-9d3f-d38dc72b4f1c" />

## 5. Confirming the Subscription

After the subscription is created, check its current status in the Subscriptions section.

For an email subscription, the initial state will generally appear as:

**Pending**

This indicates that the subscription has been created but the email endpoint has not yet completed the confirmation process.

<img width="1907" height="627" alt="image" src="https://github.com/user-attachments/assets/290d4884-ca18-4352-8f7f-14b2c88bb699" />

To activate it, follow these steps:

1. Open the email inbox associated with the subscription.
2. Find the confirmation message sent by Oracle.
3. Open the email and follow the confirmation link.
4. Complete the confirmation process.

<img width="645" height="622" alt="image" src="https://github.com/user-attachments/assets/179a1604-849d-4b31-a68b-31ff3770748b" />
<img width="723" height="855" alt="image" src="https://github.com/user-attachments/assets/da08e125-c548-4a87-83b0-c37d1e3e44b8" />

After successful confirmation, return to the OCI Notifications page and refresh the Subscriptions list.

The subscription state should now change from:

```text
Pending → Active
```
<img width="1917" height="608" alt="image" src="https://github.com/user-attachments/assets/f81d6d2d-b47f-4077-b36d-8eca60ef43af" />

An Active subscription is ready to receive messages published to its associated topic.

**Note:** If the confirmation email is not visible in your inbox, check the spam or junk folder and verify that the correct email address was provided during subscription creation.

## 6. Understanding the Topic and Subscription Relationship

The topic works as the central channel for distributing messages, while subscriptions define the destinations where those messages are delivered.

The basic communication process is:

```text
Publisher
    |
    v
Notifications Topic
    |
    +------> Subscription 1
    |
    +------> Subscription 2
    |
    +------> Subscription 3
```

For example, when a message is published to a topic connected to multiple subscriptions, OCI Notifications distributes that message to the associated active endpoints.

## 7. Important Points to Remember

- A topic acts as a communication channel for publishing messages.
- A subscription defines the destination for receiving messages.
- A single topic can be connected to multiple subscriptions.
- The subscription protocol determines how messages are delivered.
- Email subscriptions require confirmation before becoming active.
- A newly created email subscription generally remains in the Pending state until confirmation is completed.
- After successful confirmation, its status changes to Active.

## 8. Lab Summary

In this lab, we learned how to use the OCI Notifications service to establish communication channels for distributing cloud-related messages.

The practical activities included:

1. Accessing the OCI Notifications service.
2. Understanding the purpose of Topics.
3. Creating a new notification topic.
4. Selecting the appropriate compartment.
5. Understanding the role of Subscriptions.
6. Creating a subscription and selecting its protocol.
7. Confirming an email subscription.
8. Verifying the subscription status after activation.

**End of LAB 14 – OCI Topics & Notifications**