[GitExtensions 3.5 documentation](https://git-extensions-documentation.readthedocs.io/en/release-3.5/)

[Create branch](https://git-extensions-documentation.readthedocs.io/en/release-3.5/branches.html#create-branch)

[Merge](https://git-extensions-documentation.readthedocs.io/en/release-3.5/branches.html#merge-branches)

[Tag](https://git-extensions-documentation.readthedocs.io/en/release-3.5/tag.html)

Reset: 可以回到指定的commit，不會產生新的commit，參數有分soft, mixed, hard，hard會直接將工作區、暫緩區及 git 目錄都重置成目標Reset結點的資料內容，soft會保留工作區資料內容，不會異動到目前所有的實體檔案內容；也會保留暫緩區資料內容，讓暫緩區與 git 目錄資料內容是一致的。

Revert: 適合已經推出去的commit或不能reset的commit，會產生一個新的commit。

顯示reflog: git reflog

Stash: Commands -> Manage stashes

[Cherry pick](https://git-extensions-documentation.readthedocs.io/en/release-3.5/modify_history.html#cherry-pick-commit): 當某些分支上的某些 commit 是你要的，但你又不想合併那一整個分支（也許是那個分支上其它 commit 是有問題的），便可使用 git cherry-pick 指令去複製想要的 commit 過來接在目前的分支後面。

[Rebase](https://git-extensions-documentation.readthedocs.io/en/release-3.5/branches.html#rebase-branch): 切換到要rebase的分支 -> 選擇要接在哪個commit後面並按右鍵 -> Rebase current branch on -> Selected commit -> force push(如果有其他人也在共用這個分支，必須要小心，如果只有自己在用這個分支，則沒關係。) -> checkout to 'main' -> git merge 分支 -> push
(參考: https://nulab.com/zh-tw/learn/software-development/git-tutorial/how-to-use-git/branching/rebase-branch/)

[Interactive rebase](https://git-extensions-documentation.readthedocs.io/en/release-3.5/modify_history.html#interactive-rebase): 通常在還沒有推（Push）出去但感覺有點亂（或太瑣碎）的 Commit，可以先使用 Rebase 分支來整理完再推出去。

Rebase 等於是修改歷史，修改已經推出去的歷史可能會對其它人帶來困擾，所以對於已經推出去的內容，非必要的話請盡量不要使用 Rebase。