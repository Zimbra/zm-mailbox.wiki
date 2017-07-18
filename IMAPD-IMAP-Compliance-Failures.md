# IMAPD IMAP Compliance Failures

All failures were found using the Dovecot IMAPTest program.

## Copy Scenario 1

Scenario requires two connections to duplicate.

### Setup

Connection 1:
- Logs in
- Select Inbox
- APPEND 2 messages

Connection 2:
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

