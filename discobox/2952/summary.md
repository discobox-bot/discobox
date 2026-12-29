## CLI lifecycle tests

**62 tests: 61 passed, 0 failed, 1 skipped, 0 not run**

| Command | Passed | Failed | Skipped | Not run |
|---|---|---|---|---|
| `discobox run` | 7 | 0 | 0 | 0 |
| `discobox ls` | 6 | 0 | 0 | 0 |
| `discobox exec` | 6 | 0 | 1 | 0 |
| `discobox stop` | 6 | 0 | 0 | 0 |
| `discobox start` | 4 | 0 | 0 | 0 |
| `discobox restart` | 3 | 0 | 0 | 0 |
| `discobox pause` | 4 | 0 | 0 | 0 |
| `discobox rm` | 6 | 0 | 0 | 0 |
| `discobox protect` | 4 | 0 | 0 | 0 |
| `discobox unprotect` | 3 | 0 | 0 | 0 |
| `discobox rename` | 5 | 0 | 0 | 0 |
| `discobox tag` | 7 | 0 | 0 | 0 |

<details><summary>Every test</summary>

- `run`: Running with a tag that has a space in its key fails and makes no box. passed
- `run`: Running with -d prints the new box and returns while it starts. passed
- `run`: Running with a SOURCE directory that does not exist fails and makes no box. passed
- `run`: Running with no SOURCE and no terminal to ask on says what to give, and makes no box. passed
- `run`: Running with a local repository as SOURCE checks out its commit in the box. passed
- `run`: Running with a local repository leaves its uncommitted changes behind. passed
- `run`: Running with a harness that does not exist fails and makes no box. passed
- `ls`: Listing leaves an archived box out unless --archived is given. passed
- `ls`: Listing with an empty --source, an invalid tag or an argument is refused. passed
- `ls`: Listing a tag no box has prints the heading alone. passed
- `ls`: Listing shows a box as a table row, as a bare ID with -q, and as JSON with -o json. passed
- `ls`: Listing with --source - shows a box made with no source. passed
- `ls`: Listing with several --tag flags shows only the boxes that have every tag. passed
- `exec`: Executing by the box's name runs in the same box as by its ID. passed
- `exec`: Executing a program the box does not have fails and names the program. passed
- `exec`: Executing in a --workdir that does not exist fails and names the directory. skipped: the error names an internal socket, not the directory (#2931)
- `exec`: Executing a command prints its stdout and its stderr apart and exits as it does. passed
- `exec`: Executing a command passes it what is piped in. passed
- `exec`: Executing in a box that does not exist says how to find the right one. passed
- `exec`: Executing starts in the working root, or in the directory --workdir names. passed
- `stop`: Stopping a box that is already stopped succeeds and changes nothing. passed
- `stop`: Stopping a box ends what runs in it and keeps its files. passed
- `stop`: Stopping with -o json writes a result or an error for each box. passed
- `stop`: Stopping without naming a box is refused. passed
- `stop`: Stopping several boxes reports each in the order given. passed
- `stop`: Stopping a box and one that does not exist stops the first and fails for the other. passed
- `start`: Starting a box that is already running succeeds and leaves it running. passed
- `start`: Starting an archived box is refused and leaves it archived. passed
- `start`: Starting a stopped box brings it back with the same ID and files. passed
- `start`: Starting a box that does not exist says how to find the right one. passed
- `restart`: Restarting a running box ends its processes and keeps its files. passed
- `restart`: Restarting a stopped box starts it. passed
- `restart`: Restarting a box that does not exist says how to find the right one. passed
- `pause`: Pausing a box freezes it, and starting it goes on with the same processes. passed
- `pause`: Pausing a stopped box is refused and leaves it stopped. passed
- `pause`: Pausing a box that does not exist says how to find the right one. passed
- `pause`: Executing in a paused box resumes it. passed
- `rm`: Removing is also spelled delete, remove and archive. passed
- `rm`: Removing a box that is already archived succeeds and does not put its purge off. passed
- `rm`: Removing a box archives it and says until when it is kept and how to restore it. passed
- `rm`: Removing with -o json writes the result on stdout and keeps the notice on stderr. passed
- `rm`: Removing by a name two boxes share is refused, with both IDs, and archives neither. passed
- `rm`: Removing a box and one that does not exist archives the first and fails for the other. passed
- `protect`: Protecting an archived box is refused, and says to unarchive it first. passed
- `protect`: Protecting a box makes rm and purge refuse it, and it keeps running. passed
- `protect`: Protecting a box that is already protected succeeds and changes nothing. passed
- `protect`: Protecting a box that does not exist says how to find the right one. passed
- `unprotect`: Unprotecting a protected box lets it be removed again. passed
- `unprotect`: Unprotecting a box that is not protected succeeds and changes nothing. passed
- `unprotect`: Unprotecting a box that does not exist says how to find the right one. passed
- `rename`: Renaming with no name clears it, and the box is listed by another. passed
- `rename`: Renaming to an empty name is refused and the name is kept. passed
- `rename`: Renaming with -o json writes the box's ID and new name. passed
- `rename`: Renaming a box lists it by the new name, and the old one no longer finds it. passed
- `rename`: Renaming a box to a name another box has is allowed. passed
- `tag`: Tagging with --description sets the description, and an empty one clears it. passed
- `tag`: Tagging with an invalid key is refused, and says what is wrong with it. passed
- `tag`: Tagging with -o json writes the box's ID, description and tags. passed
- `tag`: Tagging with nothing to change says what to give. passed
- `tag`: Tagging with --rm removes a tag, and one the box does not have is no error. passed
- `tag`: Tagging a box prints all its tags, and ls finds it by them. passed
- `tag`: Tagging a box that does not exist says how to find the right one. passed

</details>
