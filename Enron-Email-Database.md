# Enron Email Database UseCase Documents

## Original Enron Email Database 
### Schema 
employee(eid, firstname, lastname, email_id, email2, email3, email4, folder, status)
* size: 149 tuples

message(mid, sender, date, message_id, subject, body, folder) 
* size: 252771 tuples

recipientinfo(rid, mid, rtype, rvalue, dater) 
* size: 2064442 tuples

referenceinfo(rfid, mid, reference) 
* size: 54778


## Enron Email Variational Database
### schema 
employee(eid, firstname, lastname, email_id, email2, email3, email4, folder, status, signature, encrypt)
* table presence condition: `True`
* all attribute's presence conditions are `True` except for signature and encrypt which have presence 
conditions `sign` and `encrypt` respectively.

message(mid, sender, date, message_id, subject, body, folder)
* table presence condition: `True`
* all attribute's precense conditions are `True`.

recipientinfo(rid, mid, rtype, rvalue_emial, rvalue_nickname, dater)
* table precense condition: `True`
* all attribute's precense conditions are `True` except for rvalue_email and rvalue_nickname which 
have precense conditions `Not addressBook` and `addressBook` respectively.

referenceinfo(rfid, mid, reference)
* table precense codition: `True`
* all attribute's precense conditions are `True`.

alias(eid, email, nickname)
* table precense codition: `addressBook`
* all attribute's precense conditions are `True`.

### features in Enron Email V-DB
* sign
* encrypt
* addressBook