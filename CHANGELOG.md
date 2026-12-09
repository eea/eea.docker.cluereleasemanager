# Changelog

## 3.0 (unreleased)

- Python 3.14 (python:3.14-alpine) and ClueReleaseManager 1.0.0, pinned to
  its tag instead of master. Same data, URLs and pages; no database migration,
  and rolling back to 2.3 keeps working on data written by 3.0.

- New `--processes N` server option, e.g.
  `docker run eeacms/cluereleasemanager:3.0 -p 9090 -b /var/local/eggrepo/files --processes 8`

## 2.0 (2017-07-24)

- Switch to alpine

- Drop chaperone

## 1.0 (2016-03-10)

- Initial release
