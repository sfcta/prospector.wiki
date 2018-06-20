These are steps for moving dora from under warehouse repo to its own repo fasttrips-dora.

1. Clone the source repo at a new location say C:\temp, disconnect remote origin (to be safe), and filter only the folder we need (in this case dora).
```
git clone https://github.com/sfcta/warehouse
cd warehouse
git filter-branch --subdirectory-filter dora -- --all
```

2. Clone the destination repo also in C:\temp and change directory into it.
```
git clone https://github.com/sfcta/fasttrips-dora
cd fasttrips-dora
```

3. Add source repo as a remote to destination repo, pull it in, and remove the remote
```
git remote add warehouse ../warehouse/
git pull warehouse master --allow-unrelated-histories
git remote rm warehouse
```