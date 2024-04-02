## Описание на командата `whoami`
Показва информация за потребител, група и привилегии за потребителя, който в момента е влязъл в локалната система. Ако се използва без параметри, whoami показва текущия домейн и потребителско име.

### Синтаксис

```bash
whoami [/upn | /fqdn | /logonid]
whoami {[/user] [/groups] [/priv]} [/fo <Format>] [/nh]
whoami /all [/fo <Format>] [/nh]
```

### Параметри

| Параметър | Описание |
-- | --
/upn | Displays the user name in user principal name (UPN) format.
/fqdn | Displays the user name in fully qualified domain name (FQDN) format.
/logonid | Displays the logon ID of the current user.
/user | Displays the current domain and user name and the security identifier (SID).
/groups | Displays the user groups to which the current user belongs.
/priv | Displays the security privileges of the current user.
/fo <Format> | Specifies the output format. Valid values include:table Displays output in a table. This is the default value.list Displays output in a list.csv Displays output in comma-separated value (CSV) format.
/all | Displays all information in the current access token, including the current user name, security identifiers (SID), privileges, and groups that the current user belongs to.
/nh | Specifies that the column header should not be displayed in the output. This is valid only for table and CSV formats.
/? | Displays help at the command prompt.

<!--EndFragment-->
</body>
</html>


Ако искате да получите номера на версията на операционната система чрез Windows PowerShell, въведете:


| PowerShell |
|--|
| $PSVersionTable.BuildVersion |

Ако искате да получите номера на версията на операционната система чрез PowerShell 7.x.x, въведете:

| PowerShell |
| --- |
| $PSVersionTable.OS |

Източник: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ver