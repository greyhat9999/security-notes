# OverTheWire Bandit: notes

Progress: levels 0-14 done. Updated: 21 Dec 2026.

## Concepts by level

| Level | Concept | Key command(s) | Why it works / what I learned |
|---|---|---|---|
| 0 | Logging in over SSH | `ssh` | |
| 1 | Filenames starting with `-` | `cat ./-` | |
| 2 | Spaces in filenames | quoting, escaping | |
| 3 | Hidden files | `ls -a` | |
| 4 | Finding human-readable files | `file` | |
| 5 | Searching by size and type | `find` | |
| 6 | Searching by owner, group, size | `find`, `2>/dev/null` | |
| 7 | Searching inside files | `grep` | |
| 8 | Finding the unique line | `sort \| uniq -u` | |
| 9 | Text inside binary files | `strings`, `grep` | |
| 10 | Base64 encoding | `base64 -d` | |
| 11 | ROT13 | `tr` | |
| 12 | Reversing a hexdump, nested compression | `xxd -r`, `gzip`, `bzip2`, `tar` | |
| 13 | Logging in with a private key | `ssh -i` | |
| 14 | Talking to a port directly | `nc` | |

## Things that confused me
-

## Questions I still have
-

## Commands I should memorize
-