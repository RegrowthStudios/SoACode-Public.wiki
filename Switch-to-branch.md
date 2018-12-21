Using tortoise: https://tortoisegit.org/

Right click on the SoA directory and select the following

![](https://github.com/caseymcc/SoACode-Public/raw/branch_doc/docs/images/checkout.png)

Select the branch you want (the "..." can be use to find the branch you want), for this example we are getting the develop branch. Select "Override branch if exists" if you would like to make sure what you switch to is the latest. This will overwrite any branch with same branch name on the local machine.

![](https://github.com/caseymcc/SoACode-Public/raw/branch_doc/docs/images/checkout_branch.png)

Now update the submodules, right click on the SoA directory and select "Submodule Update..."

![](https://github.com/caseymcc/SoACode-Public/raw/branch_doc/docs/images/submodule.png)

Make sure both game and Vorb are selected and hit OK

![](https://github.com/caseymcc/SoACode-Public/raw/branch_doc/docs/images/submodules.png)

Now you can run the build.bat in the SoA directory or manual run cmake and build in Visual Studio