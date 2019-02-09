## Workflow

![Git Flow Img](https://msdnshared.blob.core.windows.net/media/2016/06/ghflow.png)

* Any issues or features should create a separate branch based from master.<br>
* All branches always must be updated to master.
* Before pushing a commit, please re-base from master.
## Branches

[`master`](https://github.com/Pante/OneJourney/tree/master) : <br>
<sub>
Main branch. <br>
Commits should not be directly be committed into this branch.</sub>

[`stable`](https://github.com/Pante/OneJourney/tree/stable) : <br>
<sub>
This is a documented replicate of the main branch that denotes a stable release. <br>
Should never merge into the master branch. <br>
Must be consistently sync-ed from master.
</sub>
