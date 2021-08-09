# Commands
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| addDevice                           | ✅ | ❌ | ❌
| block                               | ✅ | ✅ | ✅
|>     setContactBlocked              | ✅ | ✅ | ✅
|>     setGroupBlocked                | ✅ | ✅ | ✅
| daemon<sup>2</sup>                              | ✅ | ❌ | ✅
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
| >   send URL as attachment          | ❌ | ❌ | ✅<sup>1</sup>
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
| sendTyping                          | ✅ | ❌ | ❌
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
| OutgoingPaymentMessageReceived      | ❌ | ❌ | ❌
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
| Receive typing messages             | ❌ | ❌ | ❌

# Utilities
| feature | plaintext CLI | json CLI | dbus |
|---------|:-------------:|:--------:|:----:|
| getAttachments                     | ✅ | ✅ | ✅
| getContactName                     | ✅ | ✅ | ✅
| getContactNumber                   | ✅ | ✅ | ✅
| getDestination                     | ✅ | ✅ | ✅
| getGroupId                         | ✅ | ✅ | ✅
| getGroupIds                        | ✅ | ✅ | ✅
| getGroupMembers                    | ✅ | ✅ | ✅
| getGroupName                       | ✅ | ✅ | ✅
| getMessage                         | ✅ | ✅ | ✅
| getSender                          | ✅ | ✅ | ✅
| getSource                          | ✅ | ✅ | ✅
| getTimestamp                       | ✅ | ✅ | ✅
| isContactBlocked                   | ❌ | ❌ | ✅
| isGroupBlocked                     | ❌ | ❌ | ✅
| isMember                           | ❌ | ❌ | ✅
| isRegistered                       | ❌ | ❌ | ✅

# Notes
1. Proposed <https://github.com/johnfreed/signal-cli>
2. Runs daemon or communicates with running daemon.
