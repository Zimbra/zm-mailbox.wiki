## Local IMAP (embedded in Zimbra mailboxd)
    35 test groups: 13 failed, 10 skipped due to missing capabilities
    base protocol: 43/366 individual commands failed
    extensions: 15/60 individual commands failed
See [IMAP Compliance Testing wiki](https://github.com/Zimbra/zm-mailbox/wiki/IMAP-Compliance-Testing) for details on how to set up and run IMAP compliance tests with Zimbra
Following commands have failing compliance tests with local IMAP:
* store
* sort-subject
* sort-size
* sort-date
* sort-arrival
* sort-addresses
* search-header
* search-flags
* search-date
* search-body
* search-addresses
* listext
* fetch-envelope
## Remote IMAP (Zimbra IMAPd)
    35 test groups: 19 failed, 10 skipped due to missing capabilities
    base protocol: 57/310 individual commands failed
    extensions: 15/56 individual commands failed

Following commands have failing compliance tests with remote IMAP:
* subscribe
* store
* sort-subject
* sort-size
* sort-date
* sort-arrival
* sort-addresses
* search-header
* search-flags
* search-date
* search-body
* search-addresses
* listext
* list
* fetch-envelope
* expunge2
* expunge
* close
* append
