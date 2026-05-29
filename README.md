# Citrix Virtual Apps and Desktops 7 Advanced Administration (1Y0-312) Free Sample Questions

Prepare for the **Citrix Virtual Apps and Desktops 7 Advanced Administration** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/citrix/1y0-312/).*

## Sample Questions

### Question 1

Which two considerations are accurate regarding the Process Management feature of Workspace Environment Management (WEM)? (Choose two.)

- A) When WhiteList is enabled, any process NOT added to the BlackList will be automatically whitelisted
- B) When using exclusions for either Local Administrators or Specified Groups, it is available for Process Blacklist, but NOT for Process WhiteList
- C) When WhiteList is enabled, any process NOT added to the WhiteList will be automatically blacklisted
- D) When adding application processes to either the BlackList or the WhiteList, they need to be designated by the full executable name

<details>
<summary>Click to reveal answer</summary>

**Answer: C) When WhiteList is enabled, any process NOT added to the WhiteList will be automatically blacklisted and D) When adding application processes to either the BlackList or the WhiteList, they need to be designated by the full executable name**
</details>

---

### Question 2

Scenario: A Citrix Engineer manages a Citrix Virtual Apps and Desktops on-premises environment, which includes the following Citrix infrastructure servers running in the datacenter:
✑ Two Citrix Gateway servers
✑ Two StoreFront servers
✑ Two Delivery Controllers
✑ One Citrix Director server
✑ One Citrix License Server
✑ Two SQL servers
The engineer needs to move the Control Layer to Citrix Cloud as part of the business goals for this year.
Which statement is true regarding Citrix Gateway for this environment?

- A) The Citrix Cloud Connector acts as a Secure Ticket Authority (STA) server on the Citrix Gateway
- B) Citrix Gateway must be moved to Citrix Cloud
- C) Citrix StoreFront must be moved to Citrix Cloud
- D) The Delivery Controllers act as Secure Ticket Authority (STA) servers on the Citrix Gateway

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The Citrix Cloud Connector acts as a Secure Ticket Authority (STA) server on the Citrix Gateway**
</details>

---

### Question 3

The main transformer setting within Workspace Environment Management (WEM) changes the WEM Agent machine so that it __________.

- A) only runs white-listed applications
- B) functions in kiosk mode
- C) can be accessed remotely using HDX
- D) intelligently adjusts RAM, CPU, and I/O resources

<details>
<summary>Click to reveal answer</summary>

**Answer: B) functions in kiosk mode**
</details>

---

### Question 4

Which statement is true regarding Citrix Workspace Environment Management (WEM) Agent?

- A) WEM Agent synchronizes with the WEM Infrastructure Service on port TCP 8287
- B) WEM Agent can be installed on the Citrix Workspace Environment Management Infrastructure Services server
- C) WEM Agent can be installed on either a Windows Desktop OS or on a Windows Server OS
- D) Norskale Agent Host Service manages WEM Agent and it runs under Network Service

<details>
<summary>Click to reveal answer</summary>

**Answer: C) WEM Agent can be installed on either a Windows Desktop OS or on a Windows Server OS**
</details>

---

### Question 5

A Citrix Engineer needs to return an environment back to normal operations after a Disaster Recovery (DR) occurred.
Which two tasks does Citrix recommend to move the users from the backup datacenter to the primary datacenter? (Choose two.)

- A) Terminate existing user sessions
- B) Block access to the Disaster Recovery datacenter
- C) Enable access to the primary datacenter
- D) Block access to the primary datacenter
- E) Enable access to the Disaster Recovery datacenter

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Terminate existing user sessions and B) Block access to the Disaster Recovery datacenter**
</details>

---

### Question 6

Scenario: A Citrix Engineer has two datacenters: Site A, the main datacenter and Site B, the secondary datacenter. Both datacenters have Citrix App Layering 4.3 installed.
How can the engineer ensure that all layers are available in Site A and Site B?

- A) Reconfigure ELM Site A and ELM Site B to use DFSR for all layers
- B) Configure layer synchronization directly between ELM Site A and ELM Site B using the Citrix App Layering console
- C) Export all the Standard Layers directly from ELM Site A to ELM Site B and export all other layers to a Windows Share, then import them to Site B
- D) Export all layers from ELM Site A to a Windows Share, then import them to Site B

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Export all layers from ELM Site A to a Windows Share, then import them to Site B**
</details>

---

### Question 7

A Citrix Engineer is in the process of updating application layers.
Which three layer integrity messages must the engineer address before finalizing the application layer? (Choose three.)

- A) User profile updates are in progress
- B) restart is pending to update drivers on the boot disk
- C) Additional users are logged on to the machine
- D) post-installation restart is pending
- E) An MSI install operation is in progress

<details>
<summary>Click to reveal answer</summary>

**Answer: B) restart is pending to update drivers on the boot disk and D) post-installation restart is pending and E) An MSI install operation is in progress**
</details>

---

### Question 8

Which two statements are valid regarding communication of Flexcast Management Architecture (FMA) services with the database? (Choose two.)

- A) Monitoring Service will NOT have an additional separate connection to a secondary database
- B) Configuration Logging will NOT have an additional separate connection to a secondary database
- C) Each of the Citrix services establishes its own direct connection to the site database
- D) Each of the Citrix services use Citrix Configuration Service (CCS) to connect to the site database
- E) Configuration Logging will have an additional separate connection to a secondary database

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Each of the Citrix services establishes its own direct connection to the site database and E) Configuration Logging will have an additional separate connection to a secondary database**
</details>

---

### Question 9

Scenario: A Citrix Engineer has recently implemented Citrix Gateway in a Citrix Virtual Apps and Desktops environment. The engineer has done the testing with the test user account for authentication and enumeration of the published resources.
During the authentication at Citrix Gateway, the test user is getting the error ''403 - Forbidden: Access is denied."
Which two configuration steps are causing this error? (Choose two.)

- A) The StoreFront address in the Citrix Gateway Session Profile matches the site address in StoreFront
- B) DNS host entry is present on StoreFront to point to the Citrix Gateway virtual server
- C) The intermediate and root certificates in Citrix Gateway console are NOT linked
- D) The call back address is set to HTTP

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The intermediate and root certificates in Citrix Gateway console are NOT linked and D) The call back address is set to HTTP**
</details>

---

### Question 10

Which two components should be managed by the customer as per Citrix recommendations, in order to move an existing on-premises Citrix Virtual Apps and
Desktops environment to Citrix Cloud? (Choose two.)

- A) Citrix ADC/Gateway
- B) Cloud Connector
- C) VDA Machines
- D) SQL Servers

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Cloud Connector and C) VDA Machines**
</details>

---

### Question 11

How can a Citrix Engineer setup synchronization of subscription data between server groups using a replication schedule?

- A) Execute a Windows PowerShell command on the StoreFront server
- B) Make changes in the subscription file on the StoreFront server
- C) Make changes in the web.config file on the StoreFront server
- D) Use the StoreFront console

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Execute a Windows PowerShell command on the StoreFront server**
</details>

---

### Question 12

Scenario: A user from the 'test.com' domain is browsing a StoreFront server from the 'corp.com' domain with URL: https://sf.corp.com. The user notices that the browser redirects to a server with URL: https://apps.test.com and again back to https://sf.corp.com. The user logged into the StoreFront store without getting any authentication prompt.
__________ is the Identity provider and __________ is the authentication method used in this scenario.

- A) sf.corp.com; Kerberos
- B) sf.corp.com; NTLM
- C) apps.test.com; SAML
- D) apps.test.com; NTLM
- E) sf.corp.com; SAML

<details>
<summary>Click to reveal answer</summary>

**Answer: C) apps.test.com; SAML**
</details>

---

### Question 13

Scenario: A Citrix Engineer is maintaining a Citrix Virtual Apps environment. The engineer has recently noticed two single-threaded applications consistently consuming 25% of the CPU resources, causing substantial performance issues for users of these servers. The engineer has deployed Workspace Environment
Management (WEM) within the infrastructure and enabled CPU Spikes Protection.
What else can the engineer enable within WEM to address this issue?

- A) Exclude Specified Processes and add the two problem applications
- B) Process Affinity and add the two problem applications
- C) CPU Clamping and set it to 10% for the two problem applications
- D) Limit Sample Time and set it to 10% for the two problem applications

<details>
<summary>Click to reveal answer</summary>

**Answer: C) CPU Clamping and set it to 10% for the two problem applications**
</details>

---

### Question 14

Which three statements are true about building multiple Elastic Layers? (Choose three.)

- A) There is no limit on how many Elastic Layers can be built as long as there is adequate SMB storage space and network bandwidth
- B) They are usually built to perform the majority of the application layer workload for users
- C) They appear identical to other application layers from a user perspective
- D) They greatly reduce the number of golden images required to be managed by Citrix App Layering
- E) They are primarily for applications with compatibility issues for specific users or groups

<details>
<summary>Click to reveal answer</summary>

**Answer: B) They are usually built to perform the majority of the application layer workload for users and C) They appear identical to other application layers from a user perspective and D) They greatly reduce the number of golden images required to be managed by Citrix App Layering**
</details>

---

### Question 15

Which service on the StoreFront server is responsible for replication of user subscriptions?

- A) Citrix Configuration Replication
- B) Citrix Service Monitor
- C) Citrix Credential Wallet
- D) Citrix Subscriptions Store

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Citrix Subscriptions Store**
</details>

---

### Question 16

Scenario: A Citrix Engineer is maintaining a Citrix Virtual Apps and Desktops environment. The engineer has deployed Workspace Environment Management
(WEM) within the infrastructure. The engineer has recently noticed that the two most commonly used applications are consuming excessive disk contention and causing bottlenecks on the servers.
Which WEM System Optimization does the engineer need to use to address this issue?

- A) Session-Based Computing/Hosted Virtual Desktop (SBC/HVD) Tuning
- B) Memory Management
- C) Process Management
- D) I/O Management

<details>
<summary>Click to reveal answer</summary>

**Answer: D) I/O Management**
</details>

---

### Question 17

Scenario: A Citrix Engineer is managing a Citrix Virtual Apps and Desktops environment. The engineer has initiated a failover in the environment and wants to redirect the users to a different StoreFront server.
How can the engineer accomplish this task?

- A) Provide users with default ICA files
- B) Redirect the StoreFront URL to a different web page
- C) Copy the web.config file to the Disaster Recovery StoreFront server
- D) Provide users with custom ICA files

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Redirect the StoreFront URL to a different web page**
</details>

---

### Question 18

Which User Layer requires the least amount of administrative effort to store user settings limited to Microsoft Outlook data and settings for a hosted shared desktop solution based on Windows Server 2012?

- A) Session Office 365
- B) Citrix Profile Management with Full
- C) Full
- D) Office 365

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Session Office 365**
</details>

---

### Question 19

Which two considerations should a Citrix Engineer be aware of when building Platform Layers within a multi-hypervisor Citrix App Layering environment? (Choose two.)

- A) Platform Layers allow for publishing a Layered Image
- B) Platform Layers are optional and are NOT required when publishing a Layered Image base
- C) The Enterprise Layer Manager (ELM) Repository storage maintains a maximum limit of five Platform Layers that can be built and maintained on it at a given time
- D) There needs to be one Platform Layer per targeted virtual environment considering the provisioning type and hypervisor destination

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Platform Layers allow for publishing a Layered Image and D) There needs to be one Platform Layer per targeted virtual environment considering the provisioning type and hypervisor destination**
</details>

---

### Question 20

Which two statements are true for Workspace Environment Management (WEM) Memory Management? (Choose two.)

- A) WEM will NOT release the process's excess RAM to the page file when the process becomes idle
- B) WEM can exclude specific processes from being optimized
- C) WEM calculates how much RAM a process is using and the minimum amount of RAM a process needs
- D) WEM optimizes specific applications during a desktop session based on priority

<details>
<summary>Click to reveal answer</summary>

**Answer: B) WEM can exclude specific processes from being optimized and C) WEM calculates how much RAM a process is using and the minimum amount of RAM a process needs**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 1Y0-312 Practice Simulator**](https://mockingowl.com/exams/citrix/1y0-312/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 1Y0-312 Exam**](https://mockingowl.com/exams/citrix/1y0-312/)

---

*1Y0-312 practice test, Citrix VAD advanced, 1Y0-312 exam, Citrix advanced admin, Citrix 7 advanced*
