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


## sudo-rs

Re-implementation of sudo in Rust, as "a drop-in replacement for common use cases, not an exact clone of Todd Miller's sudo". Installed as default sudo implementation on Ubuntu 26.04. Some features are omitted by design, some by circumstance.

Notably (for Mitogen) the format of the password prompt differs

Mitogen's test-suite tests with some feature in sudo that are omitted in sudo-rs (e.g. requiretty).

See also
- https://github.com/trifectatechfoundation/sudo-rs/blob/main/FAQ.md
- https://github.com/trifectatechfoundation/sudo-rs/blob/main/docs/undocumented-ogsudo-behavior.md