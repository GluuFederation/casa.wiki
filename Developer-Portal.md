> There is customer demand for a developer portal that allows developers to self-service their clients in the Gluu OP. This would enable developers to perform basic CRUD operations for their clients. They could also request additional scopes. For example, by default, dynamically registered clients only get the `openid`  and `uma_protection` scope. The developer may want to request the `profile` scope as well. The only process for this currently is to manually request the OP admin to grant the client additional scopes. A streamlined and repeatable process for handling this type of developer request to the OP admin would be very useful. 

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/81b85a602c31938fcb67fffb3afd7595/image.png)

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/712e6d4a49a35775fd42b7d7996019f5/image.png)

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/6c5f85a570e23d3b0ac87586f092cb29/image.png)

> The design is really important, with very thorough consideration of approvals and auditing

## Repository
[https://github.com/GluuFederation/casa-ee-plugins](https://github.com/GluuFederation/casa-ee-plugins)

## Requirements
### Casa Role
* Developer - An authenticated person who can register clients and request additional scopes. 
* Administrator - A person who can manage scope requests on behalf of an organization. 

### OpenID scopes / claims
The scope and claim which convey the Casa Role should be configurable. 


We could use `role`, which is a default `gluuPerson` attribute. We may want to create a `role` OpenID scope, and require a configurable value, like `developer` to enable client registration. 
 
If we use the `role` attribute, as mentioned above, the value could also be configurable, for example `casa_admin`<br>

### Persistance
We need to store data on developer portal. The requirements for data storage are:
* horizontally scaleable
* lightweight
* persistent

**Proposition: Redis with persistence and stunnel**

**Where the relation client-developer should be stored:**
* **CE oxAuthClient associatedPerson entry**
* **developer portal persistence**

| CE oxAuthClient | Developer portal | 
|----------------|-----------|
| All client data in one place in CE | Relation used in dev portal stored in dev portal |
| Ldap schema has field associatedPerson which is ok for now but can be difficult to have more complex structures later | we are free to design complex data structure |
 

### Messaging
Developer portal should have convenient way to define message channel to notify about approval_request/approval_decision. The messaging mechanism should allow convenient way to configure
notification channels (i.e default would be email but organization can add custom channel to trigger internal notification system).<br>
**Proposition: ?**

### Use cases
| Name  | Actor | Use Case |
| ----- | ------ | -------- |
| Create OP client | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br>2. Developer fills client form<br>3. Developer saves client<br>4. Client is created in OP |
| View OP client list | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br> 2. By default Developer sees list of owned clients |
| View OP client details  | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br> 2. Developer clicks on client name<br> 3. Developer can see details about client (Should it contain the same data as OP Client view from CE?) |
| Edit OP client | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br> 2. Developer clicks on client edit icon<br> 3. Developer can change the client data (should it be the same as in CE?)<br> 3. Data is changed in CE |
| Delete OP client | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br> 2. Developer clicks on client edit icon<br> 3. Client is deleted in CE |
| Scope requesting | Developer | 1. Developer logs into Gluu Casa<br>2. Developer clicks Developer portal tab<br> 2. Developer clicks on client edit icon<br> 3. Developer clicks on scope request button<br> 4. Developer selects scopes from list and accepts<br> 5. Request appears in pending request list, Administrator is notified (**all of Administrators?**) <br> 5. After approval client gets the scopes |
| Scope manual approval | Administrator | 1. Administrator logs into Gluu Casa<br>2. Administrator clicks Developer portal tab<br>2. Administrator clicks on pending requests<br> 3. Administrator sees requests list with client details, Developer details and requested scopes and buttons to accept/reject.<br>4. In case of rejection Administrator has to fill reason field which is forwarded to Developer <br>5.Request disappears form list, Developer is notified (email)|
| Admin scope accept script | Administrator | 1. Administrator logs into Gluu Casa<br>2. Administrator clicks Developer portal tab<br> 2. Administrator clicks on accepting scripts list<br> 3. Administrator can enter custom script (language?), per scope (group of scopes) which returns True/False<br> 4. Script is executed each time assigned scope is requested. |



## Client values to edit

| Client field | Access | Is in Developer portal | 
| -------- |-------- |--------- |
| Inum 								| READ | YES |
| Client Name:						| WRITE | YES |
| Client Description:				| WRITE | YES |
| Client Secret: 					| WRITE (plaintext?) | YES |
| Application Type:					| WRITE | YES |
| Pre-Authorization:				| WRITE | YES |
| Persist Client Authorizations:	| WRITE | YES |
| Logo URI:							| WRITE | YES |
| Client URI:						| WRITE | YES |
| Policy URI:						| WRITE | YES |
| Terms of Service URI:				| WRITE | YES |
| JWKS URI:							| ? | ? |
| JWKS:								| ? | ? |
| Sector Identifier URI:			| ? | ? |
| Subject Type:						| ? | ? |
| JWS alg Algorithm for signing the ID Token:					| ? | ? |
| JWE alg Algorithm for encrypting the ID Token:				| ? | ? |
| JWE enc Algorithm for encrypting the ID Token:				| ? | ? |
| JWS alg Algorithm for signing the UserInfo Responses:			| ? | ? |
| JWE alg Algorithm for encrypting the UserInfo Responses:		| ? | ? |
| JWE enc Algorithm for encrypting the UserInfo Responses:		| ? | ? |
| JWS alg Algorithm for signing Request Objects:				| ? | ? |
| JWE alg Algorithm for encrypting Request Objects:				| ? | ? |
| JWE enc Algorithm for encrypting Request Objects:				| ? | ? |
| Authentication method for the Token Endpoint:					| ? | ? |
| JWS alg Algorithm for Authentication method to Token Endpoint:| WRITE | YES |
| Default Maximum Authentication Age:							| ? | ? |
| Require Auth Time:											| ? | ? |
| Redirect Login URIs:											| WRITE | YES |
| Post Logout Redirect URIs: 									| WRITE | YES |
| Claim Redirect URIs:											| WRITE | YES |
| Scopes:														| WRITE(request) | YES |
| Individually Requested Claims:								| WRITE | YES |
| Response Types:												| WRITE | YES |
| Grant Types:  												| WRITE | YES |
| Contacts:														| WRITE | YES |
| Request URIs:													| WRITE | YES |
| Authorized JavaScript Origins:								| ? | ? |
| Front Channel Logout URI:										| ? | ? |
| Logout Session Required:										| ? | ? |
| Include Claims In Id Token:									| ? | ? |
| Refresh Token Lifetime:										| ? | ? |
| oxd Id:														| ? | ? |
| Disabled:														| WRITE | YES |	
| Client's Registration Expires: 								| WRITE | YES |