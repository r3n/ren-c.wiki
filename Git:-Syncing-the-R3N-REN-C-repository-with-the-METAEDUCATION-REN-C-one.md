# Synchronizing the R3N/REN-C with MetaEducation/REN-C

Use your local repository to fetch the newest state of metaeducation/REN-C 
then push this to R3N/REN-C
origin / master / upstream

0) Prerequisites:
- Your local repo must track two remote repos: metaeducation/ren-c (read) and r3n/ren-c (read+write), named say `metaeducation` and `r3n`. See `git remote help`.
- You must be in master branch.

1) `git pull metaeducation master`

2) `git push r3n master`