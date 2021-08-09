# Commands
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| addDevice                           | ✅ | ❌ | ❌
| block                               | ✅ | ✅ | ✅
|>     setContactBlocked              | ✅ | ✅ | ✅
|>     setGroupBlocked                | ✅ | ✅ | ✅
| daemon                              | ✅ | ❌ | ✅
| getUserStatus                       | ✅ | ❔ | ❔
| joinGroup                           | ✅ | ✅ | ✅
| link                                | ✅ | ❔ | ❌
| listContacts                        | ✅ | ❔ | ❔
| listDevices                         | ✅ | ❔ | ❔
| listGroups                          | ✅ | ❔ | ✅
| listIdentities                      | ✅ | ❔ | ❔
| >    listNumbers                    | ✅ | ❔ | ✅
| quitGroup                           | ✅ | ✅ | ✅
| register                            | ✅ | ✅ | ✅
| remoteDelete                        | ✅ | ✅ | ✅
| >&nbsp;sendGroupRemoteDeleteMessage | ✅ | ✅ | ✅
| >     sendRemoteDeleteMessage       | ✅ | ✅ | ✅
| removeDevice                        | ✅ | ❌ | ❌
| removePin                           | ✅ | ❔ | ❌
| send                                | ✅ | ✅ | ✅
| >   sendEndSessionMessage           | ✅ | ✅ | ✅
| >   sendMessage                     | ✅ | ✅ | ✅
| >   sendMessageWithAttachments      | ✅ | ❔ | ✅
| >   sendGroupMessage                | ✅ | ✅ | ✅
| >   sendNoteToSelfMessage           | ✅ | ✅ | ✅
| >   expiresInSeconds                | ❌ | ❌ | ❌
| >   groupCallUpdate                 | ❌ | ❌ | ❌
| >   payment                         | ❌ | ❌ | ❌
| >   preview                         | ❌ | ❌ | ❌
| >   sticker                         | ❌ | ❌ | ❌
| >   viewOnce                        | ❌ | ❌ | ❌
| sendContacts                        | ✅ | ❔ | ❌
| sendReaction                        | ✅ | ✅ | ✅
| >  sendMessageReaction              | ✅ | ✅ | ✅
| >  sendGroupMessageReaction         | ✅ | ✅ | ✅
| sendSyncRequest                     | ✅ | ❔ | ❌
| sendTyping                          | ❌ | ❌ | ❌
| setPin                              | ✅ | ❔ | ❌
| trust                               | ✅ | ❔ | ❌
| unblock                             | ✅ | ❔ | ✅
|>     setContactBlocked=false        | ✅ | ✅ | ✅
|>     setGroupBlocked=false          | ✅ | ✅ | ✅
| unregister                          | ✅ | ❔ | ❌
| updateAccount                       | ✅ | ❔ | ❌
| updateContact                       | ✅ | ❔ | ❔
| >   setContactName                  | ✅ | ❔ | ✅
| updateGroup                         | ✅ | ✅ | ✅
| updateProfile                       | ✅ | ✅ | ✅
| uploadStickerPack                   | ✅ | ❔ | ❌
| verify                              | ✅ | ❔ | ❌
| version                             | ✅ | ❔ | ✅

# Signals
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| CallMessageReceived                 | ❌ | ❌ | ❌
| MessageReceived                     | ✅ | ✅ | ✅
| > receive attachments               | ✅ | ❔ | ✅
| OutgoingPaymentMessageReceived      | ✅ | ✅ | ✅
| ReceiptReceived                     | ✅ | ✅ | ✅
| SyncMessageReceived                 | ✅ | ✅ | ✅
| TypingMessageReceived               | ❌ | ❌ | ❌

# TODO
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| Call messages                       | ❌ | ❌ | ❌
| Mentions                            | ❌ | ❌ | ❌
| Payment Notifications               | ❌ | ❌ | ❌
| Quotes                              | ❌ | ❌ | ❌
| Quoted Attachments                  | ❌ | ❌ | ❌
| Typing messages                     | ❌ | ❌ | ❌
