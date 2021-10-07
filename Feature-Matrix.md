# Commands
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
| addDevice                           | ✅ | ✅ | ✅<sup>1</sup>
| block                               | ✅ | ✅ | ✅<sup>3</sup>
| daemon<sup>2</sup>                  | ✅ | NA<sup>18, 22</sup> | ✅
| getObjectPath                       | NA<sup>22</sup> | NA<sup>22</sup> | ✅
| getUserStatus                       | ✅ | ✅ | ✅<sup>1, 13</sup>
| isAdmin                             | ❌ | ❌ | ✅<sup>1</sup>
| isMember                            | ❌ | ❌ | ✅
| isRegistered                        | ❌ | ❌ | ✅<sup>1</sup>
| joinGroup                           | ✅ | ✅ | ✅
| jsonRpc                             | ✅ | ✅ | NA<sup>22</sup>
| link                                | ✅ | ❌ | ✅
| listContacts                        | ✅ | ❌ | ✅<sup>15</sup>
| >    getContactName                 | ✅ | ❌ | ✅
| >    getContactNumber               | ✅ | ❌ | ✅
| >    isContactBlocked               | ✅ | ❌ | ✅
| >    listNumbers                    | ✅ | ❌ | ✅
| listDevices                         | ✅ | ❌ | ✅<sup>1</sup>
| listGroups                          | ✅ | ✅ | ✅<sup>19</sup>
| >    getGroupAdminMembers           | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅<sup>1</sup>
| >    getGroupIds                    | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅
| >    getGroupInviteUri              | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅<sup>1</sup>
| >    getGroupMembers                | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅
| >    getGroupName                   | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅
| >    getGroupPendingMembers         | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅<sup>1</sup>
| >    getGroupRequestingMembers      | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅<sup>1</sup>
| >    isGroupBlocked                 | ✅<sup>26</sup> | ✅<sup>26</sup> | ✅
| listIdentities                      | ✅ | ❌ | ✅<sup>1, 16</sup>
| >    listIdentity                   | ✅<sup>17</sup> | ❌ | ✅<sup>1</sup>
| listen                              | ❌ | ❌ | ✅<sup>1</sup>
| quitGroup                           | ✅ | ✅ | ✅
| receive                             | ✅ | ✅ | ✅
| register                            | ✅ | ❌ | ✅
| >   registerWithCaptcha             | ✅<sup>12</sup> | ❌ | ✅
| remoteDelete                        | ✅ | ✅ | ✅
| >&nbsp;sendGroupRemoteDeleteMessage | ✅ | ✅ | ✅
| >     sendRemoteDeleteMessage       | ✅ | ✅ | ✅
| removeDevice                        | ✅ | ✅ | ✅<sup>1</sup>
| removePin                           | ✅ | ✅ | ✅<sup>1</sup>
| send                                | ✅ | ✅ | ✅
| >   sendEndSessionMessage           | ✅ | ✅ | ✅
| >   sendMessage                     | ✅ | ✅ | ✅
| >   send URL as attachment          | ❌ | ❌ | ✅<sup>1</sup>
| >   sendGroupMessage                | ✅ | ✅ | ✅
| >   sendNoteToSelfMessage           | ✅ | ✅ | ✅
| >   groupCallUpdate                 | ❌ | ❌ | ❌
| >   payment                         | ❌ | ❌ | ❌
| >   preview                         | ❌ | ❌ | ❌
| >   sticker                         | ❌ | ❌ | ❌
| >   viewOnce                        | ❌ | ❌ | ❌
| sendContacts                        | ✅ | ✅ | ✅
| sendReaction                        | ✅ | ✅ | ✅
| >  sendMessageReaction              | ✅ | ✅ | ✅
| >  sendGroupMessageReaction         | ✅ | ✅ | ✅
| sendReceipt                         | ✅ | ✅ | ✅<sup>28</sup>
| >  sendReadReceipt                  | ❌ | ❌ | ✅
| >  sendViewedReceipt                | ❌ | ❌ | ✅<sup>1, 28</sup>
| sendSyncRequest                     | ✅ | ✅ | ✅<sup>1, 23</sup>
| sendTyping                          | ✅ | ✅ | ✅
| setPin                              | ✅ | ✅ | ✅<sup>1</sup>
| submitRateLimitChallenge            | ✅ | ✅ | ❌
| trust                               | ✅ | ✅ | ✅<sup>1, 25</sup>
| unblock                             | ✅ | ✅ | ✅<sup>4</sup>
| unlisten                            | ❌ | ❌ | ✅<sup>1</sup>
| unregister                          | ✅ | ❌ | ✅<sup>1, 21</sup>
| updateAccount                       | ✅ | ✅ | ✅<sup>1</sup>
| updateConfiguration                 | ✅ | ✅ | ✅<sup>29</sup>
| updateContact                       | ✅ | ✅ | ✅<sup>10</sup>
| >   setContactName                  | ✅ | ✅ | ✅
| >   setExpirationTimer              | ✅ | ✅ | ✅<sup>1</sup>
| updateGroup<sup>27</sup>            | ✅ | ✅ | ✅<sup>20</sup>
| updateProfile                       | ✅ | ✅ | ✅
| uploadStickerPack                   | ✅ | ❌ | ✅<sup>1</sup>
| verify                              | ✅ | ❌ | ✅
| >   verifyWithPin                   | ✅<sup>14</sup> | ❌ | ✅
| version                             | ✅ | ✅ | ✅

# Signals
| feature | daemon |  dbus |
|---------|:-------------:|------|
| CallMessageReceived                 | ❌ | ❌
| MessageReceived                     | ✅ | ✅
| > receive attachments<sup>11</sup>  | ✅ | ✅
| OutgoingPaymentMessageReceived      | ❌ | ❌
| ReceiptReceived                     | ✅ | ✅
| SyncMessageReceived                 | ✅ | ✅
| TypingMessageReceived               | ❌ | ❌

# TODO
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
| Call messages                       | ❌ | ❌ | ❌
| Attachment progress listener        | ❌ | ❌ | ❌
| Payment Notifications               | ❌ | ❌ | ❌
| Receive typing messages             | ❌ | ❌ | ❌

# Utilities
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
| getAttachments                     | ✅ | ✅ | ✅
| getDataPath                        | ❌ | ❌ | ✅<sup>1</sup>
| getDestination                     | ✅ | ✅ | ✅
| getGroupId                         | ✅ | ✅ | ✅
| getMessage                         | ✅ | ✅ | ✅
| getSender                          | ✅ | ✅ | ✅
| getSource                          | ✅ | ✅ | ✅
| getTimestamp                       | ✅ | ✅ | ✅

# With Attachment Data<sup>5</sup>
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
| content                            | ✅ | ✅ | ✅
| thumbnail<sup>9</sup>              | ✅ | ✅ | ❔
| contentType                        | ✅ | ✅ | ✅<sup>1, 6</sup>
| filename                           | ✅ | ✅ | ✅<sup>1</sup>
| remoteId                           | ✅ | ✅ | ✅<sup>1, 6</sup>
| size                               | ✅ | ✅ | ✅<sup>1, 6</sup>
| keyLength                          | ✅ | ✅<sup>1</sup> | ✅<sup>1</sup>
| width                              | ✅ | ✅<sup>1</sup> | ✅<sup>1</sup>
| height                             | ✅ | ✅<sup>1</sup> | ✅<sup>1</sup>
| voiceNote                          | ✅ | ✅<sup>1</sup> | ✅<sup>1</sup>
| caption                            | ✅ | ✅<sup>1</sup> | ✅<sup>1</sup>
| borderless                         | ❌ | ❌ | ❌
| gif<sup>7</sup>                    | NA<sup>22</sup> | NA<sup>22</sup> | NA<sup>22</sup>
| preview                            | ❌ | ❌ | ❌
| digest                             | ❌ | ❌ | ❌
| uploadTimestamp                    | ❌ | ❌ | ❌
| listener                           | ❌ | ❌ | ❌
| > cancelationSignal                | ❌ | ❌ | ❌
| resumableUploadSpec                | ✅ | ❌ | ❌

# With Message Data<sup>5</sup>
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
|    timestamp                       | ✅ | ✅ | ❔
|    message                         | ✅ | ✅ | ❔
|    expiresInSeconds                | ✅ | ✅ | ❔
|    viewOnce                        | ✅ | ✅ | ❔
|    reaction                        | ✅ | ✅ | ❔
|    quote                           | ✅ | ✅ | ❔
|    mentions                        | ✅ | ✅ | ❔
|    attachments                     | ✅ | ✅ | ❔
|    sticker                         | ✅ | ✅ | ❔
|    remoteDelete                    | ✅ | ✅ | ❔
|    contacts                        | ✅ | ✅ | ❔
|    groupInfo                       | ✅ | ✅ | ❔

# With Quote Data<sup>5</sup>
| feature | plaintext CLI | json CLI<sup>8</sup> | dbus |
|---------|:-------------:|:--------:|------|
| id                                 | ✅ | ✅ | ❔
| author                             | ✅ | ✅ | ❔
| text                               | ✅ | ✅ | ❔
| attachments<sup>9</sup>            | ✅ | ✅ | ❔

# Notes
1. Proposed via pull request <https://github.com/johnfreed/signal-cli>
2. Runs daemon or communicates with running daemon
3. Implemented indirectly: `setContactBlocked=true` or `setGroupBlocked=true`
4. Implemented indirectly: `setContactBlocked=false` or `setGroupBlocked=false`
5. Data is provided to output stream (if available from Signal servers) or accepted from input stream
6. Provided indirectly by interpreting content file written to disk
7. Obsolete (no longer part of Signal API)
8. Supports JsonRpc command.
9. A thumbnail has the data of an attachment, but is also part of a quoted attachment
10. `updateContact` is implemented indirectly through two subcommands: `setContactName` and `setExpirationTimer`
11. Attachments are written to disk, with remoteId sent over DBus
12. Provided via the `--captcha` option
13. Provided via the `isRegistered` command
14. Provided via the `--pin` option
15. Provided indirectly by the `listNumbers` command, which returns an array of contact numbers, followed by a series of calls to `getContactName` and `isContactBlocked` 
16. Provided indirectly by the `listNumbers` command, which returns an array of contact numbers, followed by a series of calls to  `listIdentity`, which returns a four-element array
17. Provided via the `--number` option
18. `daemon` command supports Json output, but not input. Use the `JsonRpc` command for Json input.
19. Provided indirectly by `getGroupIds` and a series of calls to  
  `> getGroupAdminMembers 	`
  `> getGroupIds `
  `> getGroupInviteUri `
  `> getGroupMembers 	`
  `> getGroupName 	`
  `> getGroupPendingMembers `
  `> getGroupRequestingMembers`
  `> isGroupBlocked `
20. Send the name of a zero-length file to delete the group avatar
21. Does an `unlisten` upon successful `unregister` command
22. NA = Not Applicable
23. Only works if a secondary device is running the daemon.
24. Only works if a primary device is running the daemon.
25. Does not implement the `-a, --trust-all-known-keys` option
26. Provided as part of the subcommand's `-d, --detailed` option or signal-cli's `--output=json` option.
27. Creates a new group if the groupId or base64GroupId is omitted.
28. Implemented on DBus via two methods: sendReadReceipt (merged) and sendViewedReceipt (pull request).
29. Pull request submitted to implement as SetConfiguration and GetConfiguration on DBus.