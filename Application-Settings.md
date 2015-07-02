Key                         | Type       | Default           | Usage
----------------------------|------------|-------------------|----------------
AlternateFromAddress        | string     | null              | if set, this email address will used in the From field of all email
AutologinAdmin              | bool       | false             | automatically login the administrator (disabled in production)
ClientSideLog               | false      | false             | enable logging at the browser for diagnostics
LogActions                  | bool       | false             | log all controller actions to the log file
LegacyDataLoad              | bool       | false             | Load legacy data when creating a new database 
Membership:EditablePassword | bool       | false             | allow password to be edited in membership (forces VisiblePassword to be true)
MailEnabled                 | bool       | true              | Enables the sending of email from the site
MailNonDeliveryRetryMax     | integer    | 5                 | Number of times email delivery will be attempted
MailRedirectAddress         | string     | null              | If set to am email address, all mail will be redirected to this address
MinimumPasswordLength       | 6          | integer           | used when registering/creating new members
RequireComplexPassword      | bool       | false             | require letter, number, capital and punctuation in the password
SaveUploadsToDisk           | bool       | false             | Save a copy of each uploaded file to disk
TraceFileUploads            | bool       | false             | Trace file uploads
TraceSidePages              | bool       | false             | trace the discovery of side page content to the log file
VisiblePassword             | bool       | false             | a plain text version of the password is also saved
TraceAccess                 | bool       | false             | log access discovery

