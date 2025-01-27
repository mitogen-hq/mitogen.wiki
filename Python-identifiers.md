
## Python 2

ASCII only, usually held in byte string type.

```python

re.compile(r'[A-Za-z_][A-Za-z0-9_]*')
```

## Python 3

Unicode, with NFKC, held in textual string type.

```python3
str.isidentifier()
id_start = r'\p{Ll}\p{Lm}\p{Lo}\p{Lt}\p{Lu}\p{Nl}\u1885\u1886\u2118\u212e\u309b-\u309c_'
id_continue = id_start + r'\p{Mc}\p{Mn}\p{Nd}\p{Pc}\u00b7\u0387\u1369-\u1371\u19da\u200c\u200d\u30fb\uff65'
regex.compile(f'[{id_start}][{id_continue}]*', regex.UNICODE)
```

## Refs
  - https://docs.python.org/2/reference/lexical_analysis.html#identifiers
  - https://docs.python.org/3/library/stdtypes.html#str.isidentifier
  - https://docs.python.org/3/reference/lexical_analysis.html#identifiers
  - https://www.unicode.org/Public/15.1.0/ucd/PropList.txt
  - https://pypi.org/project/regex/