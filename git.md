### github sort
```bash
function gitsort(){
  git ls-tree -r --name-only HEAD | while read filename; \
  do dt=$(git log -1 --format="%ad" --date=short  -- $filename); \
  size=$(du -sh "$filename"); echo $dt $size; done | grep -i "$@" |sort
}

function gitsort2(){
  [[ "$#" -lt 1 ]] && echo 'git ls-tree -r --name-only HEAD | while read filename; do  \
    echo "$(git log -1 --format="%ai" -- $filename) $filename"; done | grep "$@" '  && return;
  git ls-tree -r --name-only HEAD | while read filename; do  \
    echo "$(git log -1 --format="%ai" -- $filename) $filename"; done | grep -i "$@"
}
```