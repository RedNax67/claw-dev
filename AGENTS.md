# AGENTS.md — Claw Dev Agent Rules

## Tool Preferences

| Task | Use | Not |
|------|-----|-----|
| Project overview | `tokei src/ shared/` | `ls -la` |
| Find files | `fd -e ts src/` | `find src -name "*.ts"` |
| Search content | `rg 'pattern' src/ -t ts` | `grep -r` |
| Structural search | `ast-grep run --lang ts --pattern '...' src/` | complex regex |
| Query JSON | `jq '.key' file.json` | `cat file.json \| grep` |
| Replace strings | `sd 'old' 'new' file.ts` | `sed -i` |
| Run tests | `node --test tests/*.test.mjs` | — |

## Quick Reference

```bash
tokei src/ shared/                                 # codebase stats
fd -e ts src/                                      # find TS files
rg 'pattern' src/ -t ts -l                        # search content
ast-grep run --lang ts --pattern '...' src/        # structural search
jq '.dependencies' package.json                    # query JSON
sd 'old' 'new' file.ts                            # safe replace
node --test tests/*.test.mjs                       # run all tests
```
