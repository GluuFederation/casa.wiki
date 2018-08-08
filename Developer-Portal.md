> There is customer demand for a developer portal that allows developers to self-service their clients in the Gluu OP. This would enable developers to perform basic CRUD operations for their clients. They could also request additional scopes. For example, by default, dynamically registered clients only get the `openid` scope. The developer may want to request the `profile` scope, etc. as well. The only process for this currently is to manually request the OP admin to grant a client additional scopes. A streamlined and repeatable process for handling this type of developer request to the OP admin would be very useful. 

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/81b85a602c31938fcb67fffb3afd7595/image.png)

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/712e6d4a49a35775fd42b7d7996019f5/image.png)

![](https://trello-attachments.s3.amazonaws.com/5951110c522c7d63906fb656/5a6a53233903bcbabf90b144/6c5f85a570e23d3b0ac87586f092cb29/image.png)

> The design is really important, with very thorough consideration of approvals and auditing

### Requirements

| Name  | Use Case |
| ----- | -------- |
| Create OP client | 1. User logs into Developer portal<br>2. User fills client form<br>3. User saves client<br>4. Client is created in OP |
| View OP client list | 1. User logs into Developer portal<br> 2. By default user sees list of owned clients |
| View OP client details | 1. User logs into Developer portal<br> 2. User clicks on client name<br> 3. User can see details about client (Should it contain the same data as OP Client view from CE?) |
| Edit OP client | 1. User logs into Developer portal<br> 2. User clicks on client edit icon<br> 3. User can change the client data (should it be the same as in CE?)<br> 3. Data is changed in CE |
| Delete OP client | 1. User logs into Developer portal<br> 2. User clicks on client edit icon<br> 3. Client is deleted in CE |
| Scope requesting | 1. User logs into Developer portal<br> 2. User clicks on client edit icon<br> 3. User clicks on scope request button<br> 4. User selects scopes from list and accepts<br> 5. Request appears in pending request list<br> 5. After approval client gets the scopes |
| Scope manual approval | 1. Admin logs into Developer portal<br>2. Admin clicks on pending requests<br> 3. Admin sees requests list with client details, user details and requested scopes and buttons to accept/reject.<br> 4.Request disappears form list, user is notified|
| Admin scope accept script | 1. Admin logs into Developer portal<br> 2. Admin clicks on accepting scripts list<br> 3. Admin can enter custom script (language?), per scope (group of scopes) which returns True/False<br> 4. Script is executed each time assigned scope is requested. |