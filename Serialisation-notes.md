Constraints and requirements
* Concerned with Python <-> Python. Javascript treatment of integers outside float64 is a non-issue.
* Require compatibility with all supported Python versions (2.4 - 2.7, >= 3.6)
* If using code outside stdlib, then must be able to bootstrap `mitogen.core.Importer` before relying on it.
