1. checkout and pull master
3. delete vim-only branch
4. checkout vim-only
5. `git filter-branch --prune-empty --subdirectory-filter utils/vim vim-only`
6. check upstream changes
7. push new changes