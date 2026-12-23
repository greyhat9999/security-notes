# OverTheWire Bandit: notes

Progress: levels 0-14 done. Updated: 23 Dec 2026.

## Concepts by level

| Level | Concept                                                           | Key command(s)                     |
| ----- | ----------------------------------------------------------------- | ---------------------------------- |
| 0     | Logging in over SSH                                               | `ssh`                              |
| 1     | Filenames starting with `-`                                       | `cat ./-`                          |
| 2     | Spaces in filenames                                               | quoting, escaping                  |
| 3     | Hidden files                                                      | `ls -a`                            |
| 4     | Finding human-readable files                                      | `file`                             |
| 5     | Searching by size and type                                        | `find`                             |
| 6     | Searching by owner, group, size                                   | `find`, `2>/dev/null`              |
| 7     | Searching inside files                                            | `grep`                             |
| 8     | Finding the unique line                                           | `sort \| uniq -u`                  |
| 9     | Text inside binary files                                          | `strings`, `grep`                  |
| 10    | Base64 encoding                                                   | `base64 -d`                        |
| 11    | ROT13                                                             | `tr`                               |
| 12    | Reversing a hexdump, nested compression                           | `xxd -r`, `gzip`, `bzip2`, `tar`   |
| 13    | Logging in with a private key                                     | `ssh -i`                           |
| 14    | Talking to a port directly                                        | `nc`                               |
| 15    | Connecting to a port that uses TLS/SSL                            | openssl , s_client                 |
| 16    | Port scanning a range, then finding which service speaks TLS      | nmap(range) , openssl s_client     |
| 17    | Comparing two similar files                                       | diff                               |
| 18    | Running a command over SSH when the login shell is blocked        | ssh , "command"                    |
| 19    | SetUID binaries: running a program with its owner's privileges    | ls -l , "./binary command"`        |
| 20    | Setting up a listener, then having a SetUID program connect to it | `nc -l -p PORT`, `&`, `jobs`, `fg` |

## Things that confused me
- 2>/dev/null 

## Questions I still have
- As of now none 

## Commands I should memorize
- / - search in the whole server
- 2>/dev/null- used to hide permission denied/error output
- ROT13(tr method)
- gunzip , bunzip , tar -xvf

## TIPS
- You don't need to use AI/Google anything , In-fact it is for your own good to not do so.
- You can learn the usage of commands using "cmnd --help". example:- grep --help
- As for the things that you might need to google are already mentioned in the website . Termed as - Helpful Reading material
- It is better to first learn concepts and then start because in starting it might feel easy but as level progresses it is very hard to catch on without googling.