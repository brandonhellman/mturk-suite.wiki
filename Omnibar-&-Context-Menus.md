The Omnibar and Context Menu features help streamline the users workflow giving them quick access to useful functions.

---

1. [Searching MTurk](#searching-mturk)
2. [Paste MTurk Worker ID](#paste-mturk-worker-id)
3. [Contact Requester](#contact-requester)
4. [Send to HIT Catcher](#send-to-hit-catcher)

# Searching MTurk
Lets you search MTurk for HITs from the omnibar.
 
![Omnibar](https://i.gyazo.com/c1143dc3ea73bf00e12fb862a6a223a1.gif)

---

# Paste MTurk Worker ID
Right clicking inside any input field gives the option to paste your Worker ID.

![Paste MTurk Worker ID](https://i.gyazo.com/8a55584965ad149a9a6ab57853b44535.png)

---

# Contact Requester
Right clicking a requester link gives the option to contact the requester

**Expected Error**: Strange... something is not right The provided website address is not valid. Below are all HITs available.)
This error is only saying that the group id is wrong, not that the message has failed to send. The error happens because of the method used to contact the requester. MTurk requires a group id to send a message to a requester with this method, so a fake one has been used `YOURMTURKHIT`. When you send a message, MTurk will redirect you back to hit group that you contacted the requester from. Since MTurk Suite is using a fake group id, it fails and displays this error. 

![Contact Requester](https://i.gyazo.com/3d5ba989f4806aef95d365757a607452.png)

---

# Send to HIT Catcher
Right clicking a preview or accept link gives the option to send that HIT to HIT Catcher

![Send to HIT Catcher](https://i.gyazo.com/c4466b78292de69f2fad87b91965c2fb.png)