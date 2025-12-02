> I already knew that a __del__ method:
>
> - Must not reference globals or builtins, [see my "normal accidents" article](https://emptysqua.re/blog/a-normal-accident-in-python-and-mod-wsgi/).
> - Must not access threadlocals, to avoid a refleak in Python 2.6 and older (see [the bug that cost me a month](https://jira.mongodb.org/browse/PYTHON-353)).
>
> Now, add a third rule:
>
> - It must not take a lock.
>
> [Weakref callbacks](https://docs.python.org/2/library/weakref.html) must follow these three rules, too.
>
> -- https://emptysqua.re/blog/pypy-garbage-collection-and-a-deadlock/