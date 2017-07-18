# IMAPD IMAP Compliance Failures

All failures were found using the Dovecot IMAPTest program.

## Copy Scenario 1 | Test copy command 16/24 (line 28)

Scenario requires two connections to duplicate.
Note: Both connections need to connect to the IMAPD service.

### Setup

Connection 1 (IMAPD):
- Logs in
- Select Inbox
- APPEND 2 messages

Connection 2 (IMAPD):
- Logs in
- Deletes 'destination' mailbox if exists
- Creates 'destination' mailbox
- Selects 'destination' mailbox

### Actual Test

Connection 1:
- Copies 2 messages into 'destination'
 
Connection 2:
- Runs the 'noop' command
    
  Expect to see:

      * 2 exists
      * 2 recent

