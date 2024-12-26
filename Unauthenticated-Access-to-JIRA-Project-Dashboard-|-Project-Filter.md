# Unauthenticated Access to JIRA Project Dashboard | Project Filter

Category: [Info Disclosure]

[CG] You will have to manually review these for interesting content

```
+ Open Project Dashboard Found [Manually Inspect] 
  URL: https://jira/secure/ConfigurePortalPages!default.jspa?view=popular


+ Open Project Dashboard Filter [Manually Inspect] 
  URL: https://jira/secure/ManageFilters.jspa?filterView=search&Search=Search&filterView=search&sortColumn=favcount&sortAscending=false
```

Project Dashboard

`/secure/ConfigurePortalPages!default.jspa?view=popular`

![Open Project Dashboard](https://github.com/carnal0wnage/J-PWN/blob/main/img/open_project_dashboard.png)
![Open Project Dashboard](https://github.com/carnal0wnage/J-PWN/blob/main/img/open-project-dashboard2.png)

Project Filters

`/secure/ManageFilters.jspa?filterView=search&Search=Search&filterView=search&sortColumn=favcount&sortAscending=false`

![Open Project Filter](https://github.com/carnal0wnage/J-PWN/blob/main/img/open_project_filter.png)

***

From: https://hackerone.com/reports/139970
### Issue
Issue with NewRelic’s account is a bit similar to http://www.geek.com/games/valve-has-56-people-working-on-half-life-3-1572498/. It’s occurs because of wrong permissions scheme and leads to leak of some sensitive data. Whether the user is logged in or not in JIRA applications he is able to see all shared filters and dashboards. Basically, the instance is externally exposed to non-logged users.

There were detected leaking of such internal information:

employees roles, upcoming milestones, secret project and features through JIRA filters / dashsboards
Please use urls below to review this leaks:
```
https://newrelic.atlassian.net/secure/ConfigurePortalPages!default.jspa?view=popular
https://newrelic.atlassian.net/secure/ManageFilters.jspa?filterView=search&Search=Search&filterView=search&sortColumn=favcount&sortAscending=false
```
### Resolution
Analyze each specific Filter or Dashboard shared with everyone by looking for “Shared with all users”, in the “Manage Filters” and “Manage Dashboards” sections, and grant permissions to specific groups.