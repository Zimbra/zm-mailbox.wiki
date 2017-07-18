# Remote IMAP Compliance Failures

All failures were found using the Dovecot IMAPTest program.

## Copy Scenario 1 | Failure to output exists/recent on 'noop'

From: src/tests/copy 16/24 (line 28)

Scenario requires two connections to duplicate.
Note: Both connections need to connect to the IMAPD service.

### IMAP Session Transcripts

The interposing of the sessions is to signify when each command should be run and on
which connection.

#### Connection 1 (IMAPD):

    * OK zcs-dev-one.dev Zimbra IMAP4rev1 server ready
    . LOGIN user1 test123
    . OK [CAPABILITY IMAP4rev1 ACL BINARY CATENATE CHILDREN CONDSTORE ENABLE ESEARCH ESORT I18NLEVEL=1 ID IDLE LIST-EXTENDED LIST-STATUS LITERAL+ LOGIN-REFERRALS MULTIAPPEND NAMESPACE QRESYNC QUOTA RIGHTS=ektx SASL-IR SEARCHRES SORT THREAD=ORDEREDSUBJECT UIDPLUS UNSELECT WITHIN XLIST] LOGIN completed
    . SELECT Inbox
    * 0 EXISTS
    * 0 RECENT
    . APPEND Inbox () {310}
    + send literal data
    Date: Mon, 7 Feb 1994 21:52:25 -0800 (PST)
    From: Fred Foobar <foobar@Blurdybloop.COM>
    Subject: afternoon meeting
    To: mooch@owatagu.siam.edu
    Message-Id: <B27397-0100000@Blurdybloop.COM>
    MIME-Version: 1.0
    Content-Type: TEXT/PLAIN; CHARSET=US-ASCII

    Hello Joe, do you think we can meet at 3:30 tomorrow?

    * 1 EXISTS
    * 1 RECENT
    . OK [APPENDUID 1 36924] APPEND completed

#### Connection 2 (IMAPD):

    * OK zcs-dev-one.dev Zimbra IMAP4rev1 server ready
    . login user1 test123
    . OK [CAPABILITY IMAP4rev1 ACL BINARY CATENATE CHILDREN CONDSTORE ENABLE ESEARCH ESORT I18NLEVEL=1 ID IDLE LIST-EXTENDED LIST-STATUS LITERAL+ LOGIN-REFERRALS MULTIAPPEND NAMESPACE QRESYNC QUOTA RIGHTS=ektx SASL-IR SEARCHRES SORT THREAD=ORDEREDSUBJECT UIDPLUS UNSELECT WITHIN XLIST] LOGIN completed
    . DELETE destination
    . CREATE destination
    . SELECT destination

#### Connection 1

    . COPY 1 destination

#### Connection 2

##### Correct response

    . NOOP
    * 1 EXISTS
    * 1 RECENT
    . OK NOOP completed

##### Current (Incorrect) response

    . NOOP
    . OK NOOP completed

**Note:** The missing *EXISTS* and *RECENT* responses.
