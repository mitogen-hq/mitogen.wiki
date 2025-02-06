Last updated: 2025-02-06

`cfmakeraw()` is a libc function present on some Unix like operating systems.
It modifies a `struct termios` so it would place a tty in "raw mode". The
presence and behaviour aren't specified in POSIX. Different implementations
set or unset different flags.

This document is a rough comparison of implementations. 

| Cell | Meaning                                            |
|:----:| -------------------------------------------------- |
|      | This implementation does not modify this field     |
|  1   | This implementation sets this field                |
|  0   | This implementation unsets this field              |
|  Y   | Field present in IEEE Std 1003.1-2024                    |
|  N   | Field not present in IEEE Std 1003.1-2024                |

## iflag

|         | IGNBRK | BRKINT | IGNPAR | PARMRK | INPCK | ISTRIP | INLCR | IGNCR | ICRNL | IXON | IXOFF | IXANY | IMAXBEL | IUTF8 |
| ------- |:------:|:------:|:------:|:------:|:-----:|:------:|:-----:|:-----:|:-----:|:----:|:-----:|:-----:|:-------:|:-----:|
| POSIX   |   Y    |    Y   |   Y    |   Y    |   Y   |   Y    |   Y   |   Y   |   Y   |   Y  |   Y   |  Y    |    N    |   N   |
| FreeBSD |   1    |    0   |   1    |   0    |   0   |   0    |   0   |   0   |   0   |   0  |   0   |       |    0    |       |
| glibc   |   0    |    0   |        |   0    |       |   0    |   0   |   0   |   0   |   0  |       |       |         |       |
| Mitogen |   0    |    0   |   0    |   0    |   0   |   0    |   0   |       |   0   |   0  |   0   |       |    0    |       |
| Python  |   0    |    0   |   0    |   0    |   0   |   0    |   0   |   0   |   0   |   0  |   0   |   0   |         |       |

## oflag

|         | OPOST | ONLCR | OCRNL | TABDLY | TAB0 | TAB3 | ONOEOT | ONOCR | ONLRET |
| ------- |:-----:|:-----:|:-----:|:------:|:----:|:----:|:------:|:-----:|:------:|
| POSIX   |   Y   |   Y   |   Y   |   Y    |  Y   |  Y   |   N    |   Y   |   Y    |
| FreeBSD |   0   |       |       |        |      |      |        |       |        |
| glibc   |   0   |       |       |        |      |      |        |       |        |
| Python  |   0   |       |       |        |      |      |        |       |        |
| Python  |   0   |       |       |        |      |      |        |       |        |

## cflag

|         | CSIZE | CS5 | CS6 | CS7 | CS8 | CSTOPB | CREAD | PARENB | PARODD | HUPCL | CLOCAL | CCTS_OFLOW | CRTSCTS | CRTS_IFLOW | MDMBUF | CNO_RTSDTR |
| ------- |:-----:|:---:|:---:|:---:|:---:|:------:|:-----:|:------:|:------:|:-----:|:------:|:----------:|:-------:|:----------:|:------:|:----------:|
| POSIX   |   Y   |  Y  |  Y  |  Y  |  Y  |   Y    |   Y   |   Y    |    Y   |   Y   |   Y    |     N      |    N    |     N      |   N    |     N      |
| FreeBSD |   0   |     |     |     |  1  |        |       |   0    |        |       |        |            |         |            |        |            |
| glibc   |       |     |     |     |     |        |       |        |        |       |        |            |         |            |        |            |
| Mitogen |   0   |     |     |     |  1  |        |   1   |   0    |        |       |        |            |         |            |        |            |
| Python  |   0   |     |     |     |  1  |        |       |   0    |        |       |        |            |         |            |        |            |

## lflag

|         | ECHOKE | ECHOE | ECHOK | ECHO | ECHONL | ECHOPRT | ECHOCTL | ISIG | ICANON | ALTWERASE | IEXTEN | EXTPROC | TOSTOP | FLUSHO | NOKERNINFO | PENDIN | NOFLSH |
| ------- |:------:|:-----:|:-----:|:----:|:------:|:-------:|:-------:|:----:|:------:|:---------:|:------:|:-------:|:------:|:------:|:----------:|:------:|:------:|
| POSIX   |   N    |   Y   |   Y   |  Y   |   Y    |    N    |    N    |  Y   |   Y    |     N     |   Y    |    N    |   Y    |   N    |      N     |   N    |   Y    |
| FreeBSD |        |   0   |   0   |  0   |   0    |         |         |  0   |   0    |           |   0    |         |   0    |        |            |   0    |   0    |
| glibc   |        |       |       |  0   |   0    |         |         |  0   |   0    |           |   0    |         |        |        |            |        |        |
| Mitogen |        |   0   |   0   |  0   |   0    |         |         |  0   |   0    |           |   0    |         |   0    |        |            |   0    |   0    |
| Python  |        |   0   |   0   |  0   |   0    |         |         |  0   |   0    |           |   0    |         |   0    |        |            |        |   0    |

## cc

|         | VEOF | VEOL | VEOL2 | VERASE | VWERASE | VKILL | VREPRINT | VERASE2 | VINTR | VQUIT | VSUSP | VDSUSP | VSTART | VSTOP | VLNEXT | VDISCARD | VMIN | VTIME | VSTATUS | NCCS |
| ------- |:----:|:----:|:-----:|:------:|:-------:|:-----:|:--------:|:-------:|:-----:|:-----:|:-----:|:------:|:------:|:-----:|:------:|:--------:|:----:|:-----:|:-------:|:----:|
| POSIX   |  Y   |  Y   |   N   |   Y    |    N    |   Y   |    N     |    N    |   Y   |   Y   |   Y   |   N    |   Y    |   Y   |   N    |    N     |   Y  |   Y   |    N    |  N   |
| FreeBSD |      |      |       |        |         |       |          |         |       |       |       |        |        |       |        |          |   1  |   0   |         |      |
| glibc   |      |      |       |        |         |       |          |         |       |       |       |        |        |       |        |          |   1  |   0   |         |      |
| Mitogen |      |      |       |        |         |       |          |         |       |       |       |        |        |       |        |          |      |       |         |      |
| Python  |      |      |       |        |         |       |          |         |       |       |       |        |        |       |        |          |   1  |   0   |         |      |

# Links

- FreeBSD
  - https://man.freebsd.org/cgi/man.cgi?query=termios#General%09Terminal_Interface
  - https://github.com/freebsd/freebsd-src/blob/master/lib/libc/gen/termios.c#L167
- glibc
  - https://manpages.debian.org/bookworm/manpages-dev/cfmakeraw.3.en.html#The_termios_structure
  - https://sourceware.org/git/?p=glibc.git;a=blob;f=termios/cfmakeraw.c;hb=HEAD
- Mitogen
  - https://github.com/mitogen-hq/mitogen/blob/master/mitogen/parent.py#L231
- Python
  - https://github.com/python/cpython/blob/main/Lib/tty.py
- The Open Group Base Specifications Issue 8 IEEE Std 1003.1
  - https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/termios.h.html
