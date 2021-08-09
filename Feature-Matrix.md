# Commands
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| addDevice | ✅ | ✅ | ❌
| block | ✅ | ✅ | ❌
|>     setContactBlocked | ✅ | ✅ | ❌
|>     setGroupBlocked | ✅ | ✅ | ❌
| daemon | ✅ | ✅ | ❌
| getUserStatus | ✅ | ✅ | ❌
| joinGroup | ✅ | ✅ | ❌
| link | ✅ | ✅ | ❌
| listContacts | ✅ | ✅ | ❌
| listDevices | ✅ | ✅ | ❌
| listGroups | ✅ | ✅ | ❌
| listIdentities | ✅ | ✅ | ❌
| >    listNumbers | ✅ | ✅ | ❌
| quitGroup  | ✅ | ✅ | ❌
| receive | ✅ | ✅ | ❌
| > receive attachments       | ✅ | ✅ | ✅
| > receive mentions          | ✅ | ✅ | ❌
| > receive typing indicators | ✅ | ✅ | ❌
| register  | ✅ | ✅ | ❌
| remoteDelete  | ✅ | ✅ | ❌
| >     sendGroupRemoteDeleteMessage  | ✅ | ✅ | ❌
| >     sendRemoteDeleteMessage  | ✅ | ✅ | ❌
| removeDevice  | ✅ | ✅ | ❌
| removePin  | ✅ | ✅ | ❌
| send   | ✅ | ✅ | ❌
| >   sendEndSessionMessage   | ✅ | ✅ | ❌
| >   sendMessage   | ✅ | ✅ | ❌
| >   sendMessageWithAttachments   | ✅ | ❔ | ✅
| >   sendGroupMessage   | ✅ | ✅ | ❌
| >   sendNoteToSelfMessage   | ✅ | ✅ | ❌
| >   expiresInSeconds   | ✅ | ✅ | ❌
| >   groupCallUpdate   | ✅ | ✅ | ❌
| >   payment   | ❌ | ❌ | ❌
| >   preview   | ❌ | ❌ | ❌
| >   sticker   | ❌ | ❌ | ❌
| >   viewOnce   | ❌ | ❌ | ❌
| sendContacts   | ✅ | ✅ | ❌
| sendReaction   | ✅ | ✅ | ❌
| >  sendMessageReaction   | ✅ | ✅ | ❌
| >  sendGroupMessageReaction   | ✅ | ✅ | ❌
| sendSyncRequest   | ✅ | ✅ | ❌
| sendTyping   | ✅ | ✅ | ❌
| setPin   | ✅ | ✅ | ❌
| trust   | ✅ | ✅ | ❌
| unblock   | ✅ | ✅ | ❌
| unregister   | ✅ | ✅ | ❌
| updateAccount   | ✅ | ✅ | ❌
| updateContact   | ✅ | ✅ | ❌
| >   setContactName   | ✅ | ✅ | ❌
| updateGroup   | ✅ | ✅ | ❌
| updateProfile   | ✅ | ✅ | ❌
| uploadStickerPack   | ✅ | ✅ | ❌
| verify   | ✅ | ✅ | ❌
| version   | ✅ | ✅ | ❌






| send reactions            | ✅ | ✅ | ❌

# Signals
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| MessageReceived | ✅ | ✅ | ❌
| > receive typing indicators | ✅ | ✅ | ❌
| ReceiptReceived | ✅ | ✅ | ❌
| SyncMessageReceived | ✅ | ✅ | ❌




# TODO
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| Call messages             | ❌ | ❌ | ❌
| Mentions                  | ❌ | ❌ | ❌
| Payment Notifications     | ❌ | ❌ | ❌
| Quotes                    | ❌ | ❌ | ❌
| Quoted Attachments        | ❌ | ❌ | ❌
