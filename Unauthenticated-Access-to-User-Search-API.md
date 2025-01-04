# Unauthenticated Access to User Search API

Category: Information Disclosure

`/rest/api/2/user/search?username=.&maxResults=1000`

```
INFO: Checking for Unauthenticated Access to User Search API
[Testing URL]: https://JIRA/rest/api/2/user/search?username=.&maxResults=1000
- HTTP 200 but empty response 
- HTTP Code: 200
```

```
INFO: Checking for Unauthenticated Access to User Search API
[Testing URL]: http://JIRASERVER/rest/api/2/user/search?username=.&maxResults=1000
- No Unauthenticated Access to User Search Found
- HTTP Code: 401
```

References:
- [https://developer.atlassian.com/cloud/jira/platform/rest/v2/api-group-user-search/#api-group-user-search](https://developer.atlassian.com/cloud/jira/platform/rest/v2/api-group-user-search/#api-group-user-search)

- [https://stackoverflow.com/questions/26315877/jira-rest-api-get-all-users](https://stackoverflow.com/questions/26315877/jira-rest-api-get-all-users)