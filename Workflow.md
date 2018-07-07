Repository has (or will in close future) two major branches
* Master
* Dev

**Master** contains last buildable and (preferrably) bug-free release version. **One should never directly commit to master!** Master gets committed into only after merge. It's commit message should contain following items
* Version number in rN format where r is letter and N is number of version. Example: r1, r2, r45. N gets one up after each significant release - feature update of big bug fix marathon.
* Very brief explanation of what has been done.

**Dev** contains last version of the product that is being worked on. Dev is created by branching off of master. After features been implemented and tested dev is merged into master. Such action considered a release.
If one has a need of working on some feature, he should branch off of Dev and merge back into dev after work is done. Feature branches are temporary and should not exist in repo after merge.