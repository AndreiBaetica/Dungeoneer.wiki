# Unity SmartMerge Setup with Sourcetree

## Ininitial Setup

* Download sourcetree and sign in through github : https://www.sourcetreeapp.com/

* Go to Tools > Options > Diff

  Select Custom in the Merge Tool dropdown

  Type the path to UnityYAMLMerge in the Merge Command field (Mine was C:\Program Files\Unity\Hub\Editor\2019.4.18f1\Editor\Data\Tools\UnityYAMLMerge.exe)

  Type `merge -p $BASE $REMOTE $LOCAL $MERGED` in the Arguments field


* Download and setup P4merge : https://www.perforce.com/downloads/visual-merge-tool

* P4Merge will automatically be used as a fallback by sourcetree (I used Beyond Compare at first but it is not free forever)

## Resolving a merge conflict

* In sourcetree, be on branch you want to merge into
* Hit the merge button on the top and select the other branch you want to merge from
* Hit ok and a popup will appear saying that there will be merge conflicts
* click on the "uncommited changes" at the top of the history graph and at the bottom the conflicts will show as unstaged files
* right click on the unstaged file you want to conflict resolve
   * hit `resolve conflict > restart merge` then hit ok
   * right click again and then hit `resolve conflict > launch external merge tool`
   * Unity SmartMerge will do its thing and P4Merge will open if there are files that Unity Merge cannot handle (unusally tmp files, which do not matter)
* commit you changes and you are done

 