# Unauthenticated Issues with Content

Category: [Info Disclosure]

```
[Testing URL]: https://<JIRASERVER>/rest/api/2/search?jql=ORDER%20BY%20Created&maxResults=2
+ [Info Disclosure] - Unauthenticated Issues Detected
  URL: https://<JIRASERVER>/rest/api/2/search?jql=ORDER%20BY%20Created&maxResults=2
  Total Issues: 34 - Printing first 2 for validation

Issue ID      : 1921787
Issue Key     : IAM-339
Summary       : Cost Center Hierarchy in Okta UD
Description   : Requesting for CCR3 cost center hierarchy to be added to Okta Universal Directory to allow for appropriate tracking of Division within Qualtrics. These Divisions will then be used to tack billing and usage for departments.

Intent:

{color:#000000}IF CCR Level 3 THEN{color}

{color:#000000}      Qualtrics Division = CCR Level 3{color}

{color:#000000}ELSE{color}

<SNIP>
```