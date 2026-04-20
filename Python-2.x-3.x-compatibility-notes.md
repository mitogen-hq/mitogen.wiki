## Exceptions

### Exception hierachy

Python <= 3.2

- BaseException
  - Exception
    - StandardError
      - EnvironmentError
         - IOError
           - socket.error
         - OSError
    - select.error

Python >= 3.3

- BaseException
  - Exception
    - OSError
      - BlockingIOError
      - EnvironmentError
      - IOError
      - select.error
      - socket.error

Refs
- https://docs.python.org/2/library/exceptions.html#exception-hierarchy
- https://docs.python.org/3/library/exceptions.html#exception-hierarchy
- https://docs.python.org/3/whatsnew/3.3.html#pep-3151

### InterruptedError

Python 3.5+ automatically retries system calls that return EINTR.

- https://docs.python.org/3/library/exceptions.html#InterruptedError
- https://docs.python.org/3/whatsnew/3.5.html#pep-475-retry-system-calls-failing-with-eintr

## Backports

- https://github.com/PythonBackports?tab=repositories

## Files

- `open()`, `os.fdopen()`, etc return
  - `file` instances in Python 2.x
  - `io.*` instances in Python 3.x
- `io` module requires Python >= 2.6
- `BlockingIOError` requires Python >= 3.3 (first doc mention [Python 3.4](https://docs.python.org/3.4/library/exceptions.html#BlockingIOError))

### Non-blocking behaviour

In non-blocking mode, if n > 0 is specified, and no bytes are available
- [`io.RawIOBase.read(n)`](https://docs.python.org/3/library/io.html#io.RawIOBase.read) returns `None`
- [`io.BufferedIOBase.read(n)`](https://docs.python.org/3.14/library/io.html#io.BufferedIOBase.read) is allowed to return `None` or raise `BlockingIOError`. `io` code returns `None`
- [`io.BufferedReader.read(n)`](https://docs.python.org/3.14/library/io.html#io.BufferedReader.read) is the same as `io.BufferedIOBase.read(n)`

### In-memory IO

- `cStringIO.StringIO` (Python >= 1.2)
  - accepts mix of byte-strings and ascii encodable unicode.
  - Always outputs a byte-string.
  - `cStringIO.StringIO(some_str)` returns a read-only type, without a `write()` method.
  - `cStringIO.StringIO()` returns a read-write type.

- [`StringIO.StringIO`](https://docs.python.org/2/library/stringio.html) (Python >= 1.5)
  - accepts mix of byte-strings and unicode.
  - If any input is uncode, then output is unicode, otherwise output is byte-string.
  - If any input byte-string is not ascii encodable, then `getvalue()` raises `UnicodeError`.

- [`io.BytesIO`](https://docs.python.org/3/library/io.html#io.BytesIO) (Python >= 2.6)
  - accepts and returns byte-strings
  - Always same type, always readable and writable

- [`io.StringIO`](https://docs.python.org/3/library/io.html#io.StringIO) (Python >= 2.6; native implementation Python >= 2.7)
  - accepts and returns unicode strings
  - Always same type, always readable and writable

See also https://github.com/mitogen-hq/mitogen/issues/1391, https://gist.github.com/moreati/6e0239e9057e8fda147ce12321011e5d

## Special (dunder) methods

|               | 2.x returns    | 3.x returns    |
|---------------|----------------|----------------|
| `__bytes__`   | --             | bytes          |
| `__repr__`    | bytes          | unicode string |
| `__str__`     | bytes          | unicode string |
| `__unicode__` | unicode string | --             |

## subprocess

- Python >= 2.4
- Python >= 2.6: Popen.send_signal(s), Popen.terminate(), Popen.kill()
- Python >= 3.3: Popen.communicate(..., timeout)