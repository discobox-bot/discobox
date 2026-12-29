## End-to-end CLI tests

- Pull request's commit: `3d1237ce88a5d3c3692da9ca9f98c238a64172c1`
- Merged with `main` at: `0fed8a345bdee09f83bd48571752e8dacacec10e`
- `git describe --tags`: `v0.21.0-rc.2-532-g3b5490cb2`
- `discobox version`: `client version 3b5490cb2740`

**63 tests: 62 passed, 0 failed, 1 skipped, 0 not run**

| Command | Passed | Failed | Skipped | Not run |
|---|---|---|---|---|
| `discobox exec` | 6 | 0 | 1 | 0 |
| `discobox ls` | 7 | 0 | 0 | 0 |
| `discobox pause` | 4 | 0 | 0 | 0 |
| `discobox protect` | 4 | 0 | 0 | 0 |
| `discobox rename` | 5 | 0 | 0 | 0 |
| `discobox restart` | 3 | 0 | 0 | 0 |
| `discobox rm` | 6 | 0 | 0 | 0 |
| `discobox run` | 7 | 0 | 0 | 0 |
| `discobox start` | 4 | 0 | 0 | 0 |
| `discobox stop` | 6 | 0 | 0 | 0 |
| `discobox tag` | 7 | 0 | 0 | 0 |
| `discobox unprotect` | 3 | 0 | 0 | 0 |


### Skipped: TestExec: Executing in a --workdir that does not exist fails and names the directory

the error names an internal socket, not the directory (#2931)

