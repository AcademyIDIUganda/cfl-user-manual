# Patient dashboard

After clicking the desired patient from the "Find patient" page, the user is sent to the patient dashboard.
It consists of a few sections:

1. Header (Name, Location, phone number, Status)
2. Widgets(Patient Flags,visits, Messages)
3. General Actions panel

![patient_dashboard.png](../images/patient_dashboard.png)


### Header

The Patient header displays basic information about the patient provided during the registration process. 
Additionally, generated and assigned ID and status of the patient are displayed.

Right after registration, the patient status is set to “No consent”. It’s required to obtain consent due to gaining a possibility to send automated Connect for Life™ messages.

The status can be changed to ‘Consent’ in three ways:
* Via a phone call initiated from the general actions panel (outbound call)
* Via the patient dialing in to the provided number (inbound call)
* Via the application user manually changing the status in the header

The patient header is displayed on every page.

### Widgets

Information displayed on the widgets reflects the provided data.

* The "Messages" widget shows the best contact time scheduled for patient and caregiver(s) if added.
* The "Visit" widget is populated with visit dates for the patient if any and with a provision of adding other upcoming visits.
* The "Patient flags" widget draws attention to issues that can be alarming. Exemplary flags:
    * No consent - this flag is raised if consent is not given
    * Missed call flag — this flag is raised when a patient missed a scheduled reminder even after 3 retries.
    * Wrong pin - is raised in a case when patient provides the wrong pin 3 times during one phone call
    * Reported symptoms or other feedback reported during the call by a patient
    

### General actions
![general_actions.png](../images/general_actions.png)
The "General actions" panel consists of links to the modules that are needed to manage the patient in CFL. The description of the items in the panel is available below.

#### Patient profile

This link allows editing patient information.

All of the provided changes are applied after saving the edit profile form. To save this form, the user needs to click on the “Confirm” button in the “Confirm” section.


#### Messages

This link navigates the user to the "Messages" page. See the "[Messaging Module](User-Messages.md)" documentation for further information.

#### Visits

This link sends the user to the "Visit" page. See the "[[Visits module|User-Visits]]" documentation for further information.


#### Update the staus

This link opens a pop up which allows to activate or deactivate a patient, The status activation is part of the requirements for a patient to receive messages from the CFL system

To make sure that the person receives messages, the status of this person should be “Activated”. The status is shown in the header. If the person’s status is “No consent” or “Deactivated”, messages will be scheduled, but not sent.

The concept of consent is implemented so that patient do not receive unwanted messages. The requirement of obtaining consent before sending messages can be enabled or disabled by the application administrator. Newly registered patients or caregivers have a “No consent” status set by default.

To get consent, we use this update status.

Another option is a doctor initiates a phone call by clicking “Initiate call” in the general actions panel. The call is initiated immediately and allows the person to provide (or deny) consent to receive messages.



#### Initiate call

This link is used to obtain a patient's consent to receive messages. While clicking this link, a phone call is performed to the provided phone number and a message asking for the consent is played. The patient needs to provide "yes" or "no" answer in order to change the patient status.

Positive answers result in status change to "Activated"; negative answers don't change anything on the patient profile.

**Note**: Call initiation for patients with statuses activated and deactivated results in the phone call to the provided phone number, but the patient is not asked for consent anymore.

