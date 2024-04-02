## Описание на командата `ver`
Показва номера на версията на операционната система. Тази команда се поддържа в командния ред на Windows (Cmd.exe), но не и във всяка версия на PowerShell.

### Синтаксис

```bash
ver
```

### Параметри

| Параметър | Описание |
|--|--|
| /? | Показва помощ в командния ред. |


Ако искате да получите номера на версията на операционната система чрез Windows PowerShell, въведете:


| PowerShell |
|--|
| $PSVersionTable.BuildVersion |

Ако искате да получите номера на версията на операционната система чрез PowerShell 7.x.x, въведете:

| PowerShell |
| --- |
| $PSVersionTable.OS |

Източник: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ver