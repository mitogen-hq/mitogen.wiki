## Sudoers

### Defaults

```
Defaults ...            # Any user      on any host  running any command  as any user
Defaults@db01 ...       # Any user      on db01      running any command  as any user
Defaults!frob ...       # Any user      on any host  running frob         as any user
Defaults:alice ...      # User alice    on any host  running any command  as any user
Defaults:%admins ...    # Group admins  on any host  running any command  as any user
Defaults>alice ...      # Any user      on any host  running any command  as user alice
Defaults>%admins ...    # Any user      on any host  running any command  as member of group admins
```

See
 - https://www.sudo.ws/docs/man/sudoers.man/#Defaults
