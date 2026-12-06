# Linux Admin Labs

Hands-on Linux practice on Ubuntu (VirtualBox). I'm a Computer Science
student at Vistula University, Warsaw, learning Linux administration and
networking.

## Labs

### Lock script (file locking with flock)
Files: lock_script.sh and the screenshot

lock_script.sh reads a counter from /tmp/shared_counter.txt, adds 1,
and writes it back. It takes an exclusive lock first, so only one
process can update the counter at a time.

Test: 10 copies running at the same time.

for i in {1..10}; do ./lock_script.sh & done; wait

Result: the counter went from 0 to exactly 10, with each process taking
its turn.

Commands and concepts used:
- flock -x 200: takes an exclusive lock and waits if it is taken
- flock -u 200: releases the lock
- exec 200>file: opens a file descriptor for the lock file
- $$: the process ID of the running script
- & and wait: run in the background, then wait for all to finish

## Also practiced
- Background jobs, ps, top, and process states
- Writing output to files with >>
- Bash loops and arithmetic

## Next
Users and permissions, apt, systemctl, SSH, cron
