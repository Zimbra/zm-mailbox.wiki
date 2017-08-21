## Current IMAP Compliance Test Results for Zimbra 8.7.11 GA

    35 test groups: 13 failed, 10 skipped due to missing capabilities
    base protocol: 43/340 individual commands failed
    extensions: 15/60 individual commands failed
See [IMAP Compliance Testing wiki](https://github.com/Zimbra/zm-mailbox/wiki/IMAP-Compliance-Testing) for details on how to set up and run IMAP compliance tests with Zimbra.

Following commands have failing compliance tests:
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