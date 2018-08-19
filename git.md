### github sort
```bash
function gitsort(){
  [[ "$#" -lt 1 ]] && echo 'git ls-tree -r --name-only HEAD | while read filename; do  \
    echo "$(git log -1 --format="%ai" -- $filename) $filename"; done | grep "$@" '  && return;
  git ls-tree -r --name-only HEAD | while read filename; do  \
    echo "$(git log -1 --format="%ai" -- $filename) $filename"; done | grep "$@"
}
```