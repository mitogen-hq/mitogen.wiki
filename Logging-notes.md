# Levels

<table>
<thead>
  <tr>
    <th>Python</th>
    <th>Syslog</th>
    <th>OpenSSH</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>CRITICAL<br>ERROR<br>WARNING<br>INFO<br>DEBUG</td>
    <td>emergency<br>alert<br>error<br>warning<br>notice<br>informational<br>debug</td>
    <td>FATAL<br>ERROR<br>INFO<br>VERBOSE<br>DEBUG1<br>DEBUG2<br>DEBUG3</td>
  </tr>
</tbody>
</table>

# Fork handling

[`_register_at_fork_acquire_release()`](https://github.com/python/cpython/commit/19003841e965bbf56fd06824d6093620c1b66f9e)
2018-09-14
added: 3.8.0
backported: 3.7.1

[`_register_at_fork_reinit_lock()`](https://github.com/python/cpython/commit/64aa6d2000665efb1a2eccae176df9520bf5f5e6)
2019-05-07
added: 3.8.0
backported: 3.7.4

[`Handler._at_fork_reinit()`](https://github.com/python/cpython/commit/4c3da783cffb8471303fbae3e09f3d67b31c3d06)
2020-04-13
added: 3.9.0
backported: none

[`acquireLock()` -> `_prepareFork()`](https://github.com/python/cpython/commit/74723e11109a320e628898817ab449b3dad9ee96)
2023-09-27
added: 3.13.0
backported: none