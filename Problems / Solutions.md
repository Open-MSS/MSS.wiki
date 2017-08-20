## Installation ##


```
#!python

conda install mss
Fetching package metadata .........
CondaHTTPError: HTTP 401 UNAUTHORIZED for url <https://conda.anaconda.org/conda-forge/linux-64/repodata.json>
Elapsed: 00:00.564134
CF-RAY: 391820b9acff1adb-DUS

The remote server has indicated you are using invalid credentials for this channel.

If the remote site is anaconda.org or follows the Anaconda Server API, you
will need to
  (a) remove the invalid token from your system with `anaconda logout`, optionally
      followed by collecting a new token with `anaconda login`, or
  (b) provide conda with a valid token directly.

Further configuration help can be found at <https://conda.io/docs/config.html>.
```

adding this to ~/.condarc seemed to help:

add_anaconda_token: false

e.g.



```
#!python

more .condarc
channels:
  - defaults
  - conda-forge
add_anaconda_token: false
```