# Unauthenticated Access to JIRA Admin Projects

Category: [Info Disclosure]

[CG] These can be interesting in that it might show you that a target is also running Confluence or Bamboo or leak other domains/internal sites/

```
INFO: Checking for Unauthenticated Access to JIRA Admin Projects
[Testing URL]: http://JIRASERVER/rest/menu/latest/admin?maxResults=1000

+ Unauthenticated Access to JIRA Admin Projects Detected
  URL: http://JIRASERVER/rest/menu/latest/admin?maxResults=1000

  Admin Projects Details:
    - Key: admin
      Link: http://JIRASERVER/secure/project/BrowseProjects.jspa?s=view_projects
      Label: Jira administration
      Tooltip: 
      Local: True
      Self: True
      Application Type: jira
```

200 with Jira + Confluence
```
INFO: Checking for Unauthenticated Access to JIRA Admin Projects
[Testing URL]: https://221.148.60.75/jira/rest/menu/latest/admin?maxResults=1000

+ Unauthenticated Access to JIRA Admin Projects Detected
  URL: https://221.148.60.75/jira/rest/menu/latest/admin?maxResults=1000

  Admin Projects Details:
    - Key: admin
      Link: https://its.iz4tech.com/jira/secure/project/BrowseProjects.jspa?s=view_projects
      Label: JIRA 관리
      Tooltip: 
      Local: True
      Self: True
      Application Type: jira
    - Key: admin
      Link: https://its.iz4tech.com/wiki/admin/console.action
      Label: Confluence 관리
      Tooltip: 
      Local: False
      Self: False
      Application Type: confluence
```


401 
```
INFO: Checking for Unauthenticated Access to JIRA Admin Projects
[Testing URL]: http://JIRASERVER/rest/menu/latest/admin?maxResults=1000

- No unauthenticated access to JIRA admin projects detected on: http://JIRASERVER/rest/menu/latest/admin?maxResults=1000
- HTTP Code: 401
```

