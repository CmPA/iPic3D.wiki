# Setting up your git account

In this quick reference guide we suppose that you already have a GitHub account (we'll call it _johndoe_ here) and an initial understanding on how git works. This is intended as a "quick reference" so the commands are not extensively described.

Start by setting up your GitHub account in your PC:

`git config --global user.name "John Doe"`

`git config --global user.email "johndoe@ggmail.com"`

# Forking

The main iPic3D repository is owned by the CmPA organization. Developers only have read access to this repository. To make modifications to the code you have to follow the instructions in this page.

**Forking**: creating a copy of the CmPA/iPic3D repository in your account: johndoe/iPic3D

![Forking iPic3D](http://s24.postimg.org/6gcery7d1/githubsetup_fork.png)

To fork, go to the [CmPA/iPic3D repository](https://github.com/CmPA/iPic3D) and click on the "Fork" button at the top right of the web page. You'll end up with a personal copy of the repository in your own GitHub Account.

# Cloning

Downloading the repository to your PC:

`git clone https://github.com/johndoe/iPic3D`

This process creates a connection between your PC and your GitHub repository. By default the connection is called _origin_.

![Cloning iPic3D](http://s7.postimg.org/50q1e9gh7/githubsetup_origin.png)

To verify, the following command will list all your connections with _remote_ repositories:

`git remote -v`

The main branch of the repository is called _master_. You can verify using the command:

`git branch -a`

# Set up the upstream

To keep up to date with the latest modifications done by other developers, you must also create a connection between your PC repository and the CmPA/iPic3D repository (upstream):

`git remote add upstream https://github.com/CmPA/iPic3D`

Check again the remote connections:

`git remote -v`

![Adding upstream to iPic3D](http://s22.postimg.org/ruoml4bzl/githubsetup_upstream.png)

# Download the latest version

Before making new modifications to your code, remember regularly downloading the latest version of the CmPA/iPic3D code. This process is called _fetching_.

## Recovering the CmPA repository modifications

To gather information about the latest version of the code from the CmPA repository type:

`git fetch upstream`

This command will update all the information about the _upstream_ remote, including the modifications in each one of the available branches. Note that new local branches may be created and existing ones (like the _master_ branch) can be pointing to a new remote location.

Always verify the branch configuration using `git branch -a`.

## Access the CmPA branches

Now you can link a local branch to the remote CmPA repository. For example to link the master branch:

`git branch CmPA-master upstram/master`

will create the `CmPA-master` branch in your local directory that will track the CmPA repository. Using the same method you can link other branches together:

`git branch <my-new-local-branch> upstream/<CmPA-branch-to-link-to>`

were `<CmPA-branch-to-link-to>` must be listed after the `git branch -a` command.

## Merging the local branch with your local master branch

Now merge the new branch to your master branch. First change to your master branch:

`git checkout master`

and then perform the merge of the desired branch:

`git merge <my-new-local-branch>`

## Merging the upstream branch directly

You can also directly merge an upstream branch using the command:

`git merge upstream/<upstream-branch>`

![Merging upstream](http://s21.postimg.org/lm7flwmuf/githubsetup_upstreammerge.png)

# Modifying the code

Now is the time to make all the modifications you wanted to.

Remember that it's a good idea to use the _master_ branch only to fetch the CmPA/iPic3D modifications and merge.

Create a new branch for each major feature that you want to add to the code:

`git branch newfeature`

Switch to the new branch:

`git checkout newfeature`

Now you can make all the modifications.

Remember that you're working in your local repository. You can commit as often as you like to this repository. In the next section we'll see how to clean the mess that developers create when doing commits. Don't worry about it right now.

# Doing commits
Remember that you can [configure your favorite text editor to work with git (here is an example for Meld)](http://vpalos.com/1370/visualizing-git-diffs-in-meld/).

To create a commit in you local repository use:

`git commit`

In the editor use the first line for the title and the following lines for the description of the modifications made. Be as clear and detailed as possible. Remember that you can also use the # symbol to point to specific issues or you can point to a given commit using the `username/repository@commitHash` markdown feature.

# Cleaning the commits

Before uploading your code to GitHub remember to:

1. Download the latest version from the upstream (CmPA/iPic3D) repository.
2. Merge the latest modifications.
3. Cleaning your commits.

This last point is accomplished by using the _rebase_ command.

First check your log to identify the commits that you have made:

`git log`  or `git log --pretty=oneline`

Sometimes people make commits that don't work 100%. If you want to edit, squash, remove, modify the last 3 commits of your local version before uploading the code to GitHub, use the command:

`git rebase -i HEAD~3`

This will launch an interactive session using your text editor.

Detailed instructions on how to clean your commits are given in the following web page:
[Git interactive rebase](https://help.github.com/articles/interactive-rebase)

WARNING: Do not rebase any commit downloaded from the CmPA/iPic3D page. Only rebase your own commits.

# Make a pull request

Once your commit history is up to date you can now ask for your modifications to be included in the main repository.

Push (upload) your development branch into your GitHub repository:

`git push origin newfeature`

You could also first merge the newfeature branch with the master branch and then upload the master to GitHub:

`git checkout master`

`git merge newfeature`

`git push origin master`

![Merging newfeature](http://s23.postimg.org/cu493g5vf/githubsetup_newfeaturemerge.png)

Now go to the your web repository johndoe/iPic3D. Change to the correct branch (newfeature or master) and then click on the _Pull request_ button.

The request is now in the hands of the manager of the CmPA/iPic3D repository. He/She may accept your new features, comment, ask for modifications or refuse your request.

The _Pull request_ is added to the _Issues_ list in the CmPA/iPic3D repository. While the request is still open you can _push_ modifications of your code from your PC to your johndoe/iPic3D account, and these modifications will be added automatically to the _Pull request_.

![Pull request on iPic3D](http://s10.postimg.org/5oaat55ll/githubsetup_pullreq.png)