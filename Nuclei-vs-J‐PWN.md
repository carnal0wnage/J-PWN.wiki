```
nuclei -u http://jira.domain.com:8080

                     __     _
   ____  __  _______/ /__  (_)
  / __ \/ / / / ___/ / _ \/ /
 / / / / /_/ / /__/ /  __/ /
/_/ /_/\__,_/\___/_/\___/_/   v3.3.8

		projectdiscovery.io

[INF] nuclei-templates are not installed, installing...
[INF] Successfully installed nuclei-templates at /Users/cg/nuclei-templates
[INF] Current nuclei version: v3.3.8 (latest)
[INF] Current nuclei-templates version: v10.1.1 (latest)
[WRN] Scan results upload to cloud is disabled.
[INF] New templates added in latest release: 154
[INF] Templates loaded for current scan: 7607
[INF] Executing 7425 signed templates from projectdiscovery/nuclei-templates
[WRN] Loading 182 unsigned templates for scan. Use with caution.
[INF] Targets loaded for current scan: 1
[INF] Templates clustered: 1702 (Reduced 1602 Requests)
[INF] Using Interactsh Server: oast.me
[INF] Skipped jira.domain.com:8080 from target list as found unresponsive 30 times
```
```
python3 j-pwn.py --single http://jira.domain.com:8080    


             ██╗      ██████╗ ██╗    ██╗███╗   ██╗
             ██║      ██╔══██╗██║    ██║████╗  ██║
             ██║█████╗██████╔╝██║ █╗ ██║██╔██╗ ██║
        ██   ██║╚════╝██╔═══╝ ██║███╗██║██║╚██╗██║
        ╚█████╔╝      ██║     ╚███╔███╔╝██║ ╚████║
         ╚════╝       ╚═╝      ╚══╝╚══╝ ╚═╝  ╚═══╝
         ** Hack the Planet ** [carnal0wnage]


        
[Scanning] : http://jira.domain.com:8080
Checking: http://jira.domain.com:8080/
+ JIRA is running on: http://jira.domain.com:8080 

JIRA Server Information:
  Base URL        : http://jira.domain.com:8080
  Version         : 8.11.1
  Deployment Type : Server
  Build Number    : 811002
  Build Date      : 2020-08-17T00:00:00.000+0800
  Server Title    : 锐雅协作

- Running Vuln Checks
```

