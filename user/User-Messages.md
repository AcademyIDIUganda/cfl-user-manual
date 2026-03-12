# Messages Module


## Introduction
The messages module is used to set up message templates for use in sending reminders to patients 

Messages module is accessed through the patient dashboard on the General Actions.
The calendar is the first section to view under this module.

## Calendar overview
The patient's Calendar Overview screen displays all the scheduled messages that a patient receives. 
The first tab of the calendar, which is selected by default, shows all the messages sent directly to the patient. 

![calender_page.png](../images/calender_page.png)

#### 1. Displayed messages

* The calendar is always empty before saving any message on the Manage Messages page.
* When the messages are already saved and scheduled, they appear in the calendar as tiles.
* Every tile contains information about the message type and the message’s result indicator.
* The result indicator notifies whether the message has been already received (green icon), missed (red icon) or scheduled in the future (grey icon).
* The scheduled messages scheduled whose status is deactivated appear as greyed out.
* The time of delivering the message is always displayed above the name of the message type in the tile.


#### 2. How patients subscribe to a Message
Each patient registered in the system can receive a set of configured messages of different types and content.

While on the Message Page, click on the "Manage Messages" button which navigates to the screen where the message schedule can be altered.

"Manage Messages" for patients provides an overview of the message schedule in the form of a table. The table depicts the patient.


![manage_messages_page.png](../images/manage_messages_page.png)

To activate a message for a patient 
1. Click on the pencil icon of the message the patient is subscribed to 
2. Check the service type of interest. This can be Call, SMS or WhatsApp 
3. Click confirm to save the information provided and 

![manage_msg_activate.png](../images/manage_msg_activate.png)



## Status and consent

To make sure that the person receives messages, the status of this person should be “Activated”. The status is shown in the header. If the person’s status is “No consent” or “Deactivated”, messages will be scheduled, but not sent.

The concept of consent is implemented so that patient do not receive unwanted messages. The requirement of obtaining consent before sending messages can be enabled or disabled by the application administrator. Newly registered patients or caregivers have a “No consent” status set by default.

To obtain consent, a doctor initiates a phone call by clicking “Initiate call” in the general actions panel. The call is initiated immediately and allows the person to provide (or deny) consent to receive messages.


In case of providing consent, the person’s status changes to “Activated”. In the other case, the status remains “No consent”.

If the application administrator disables the consent feature, the doctor manually changes the patient’s or caregiver’s status from “Deactivated” to “Activated” with no additional confirmation required from them.

