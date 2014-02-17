Structure of branches
=====================

Below are information for a typical workflow. We use the following
branching model:

+---------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Branch        | Description                                                                                                                                                                                                                                                                                                                                                                                                           |
+===============+=======================================================================================================================================================================================================================================================================================================================================================================================================================+
| master        | Developments are merged into the master branch when they are complete.                                                                                                                                                                                                                                                                                                                                                |
+---------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| features      | Features are developed on separate branches that are branched from ``master``. Feature branches should have a descriptive name, such as ``solarCollector``. Once a feature is completed, issue a pull request to the ``master`` branch.                                                                                                                                                                               |
+---------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| release       | Official releases are prepared on this branch. In this branch, the ``Annex60`` directory does not contain the version number, as this would make it impossible to automatically merge pull requests through the github web interface. The ``Annex60`` directory contains the ``help`` directory with the html help files. Since the ``Districts`` library is experimental, it is not on the ``release`` branch.   |
+---------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| 1.2\_build3   | These branches include official releases. They are built automatically from the ``release`` branch and tagged as ``v1.2_build3``. The ``Annex60`` directory is renamed to include the version number, such as ``Annex60 1.2``.                                                                                                                                                                                    |
+---------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Official versions are tagged and developed from the ``release`` branch.

Hence, all development forks of and, once it is tested and stable,
merges into the ``master`` branch. The ``release`` branch only gets
updated with code that is close to a release.

Make changes on the master of your own fork
-------------------------------------------

To fork the main branch to your own repository, make changes there, and
issue a pull request, proceed as follows:

First, on the web interface, press *Fork* to fork the repository to your
account. Next, run

.. code:: bash

    git clone https://github.com/YOUR_LOGIN/modelica-annex60.git
    # Make some changes
    cd modelica-annex60/
    # Add a remote upstream so that you can get changes from the master branch
    git remote add upstream https://github.com/iea-annex60/modelica-annex60.git
    # Fetch upstream changes, without changing local files
    git fetch upstream
    emacs README.md 
    git commit -m "Made changes to README.md" README.md
    # Merge the changes from the upstream master (the main repo) with your local files
    git merge upstream/master
    # Push the changes to your repository
    git push

Finally, on the web interface of your account, issue a *Pull Request* so
that the changes are merged to the ``master`` branch.

Make changes using a branch of the master branch
================================================

To add a new feature, we branch of from the ``master`` branch, add the
feature, and when it is stable, issue a pull request from the branch to
the ``master``. As an example, we show below how to modify the
``README.md`` file using a branch we call ``updateReadme``.

.. code:: bash

    git clone https://github.com/iea-annex60/modelica-annex60.git
      Cloning into 'modelica-annex60'...
      remote: Counting objects: 68, done.
      remote: Compressing objects: 100% (35/35), done.
      remote: Total 68 (delta 13), reused 66 (delta 11)
      Unpacking objects: 100% (68/68), done.
    cd modelica-annex60/
    git branch
      * master
    git checkout master
      Already on 'master'
    git checkout -b updateReadme
      Switched to a new branch 'updateReadme'
    git branch
        master
      * updateReadme
    echo "Added a line in updateReadme" >> README.md 
    git commit -m "Updated README.md" README.md 
      [updateReadme 25b562c] Updated README.md
       1 file changed, 1 insertion(+)
    git push origin updateReadme
      Counting objects: 5, done.
      Delta compression using up to 4 threads.
      Compressing objects: 100% (3/3), done.
      Writing objects: 100% (3/3), 397 bytes, done.
      Total 3 (delta 0), reused 0 (delta 0)
      To https://github.com/iea-annex60/modelica-annex60.git
       * [new branch]      updateReadme -> updateReadme
    echo "Added a second line in updateReadme" >> README.md 
    git commit -m "Updated README.md a second time" README.md 
      [updateReadme f8f29c5] Updated README.md a second time
       1 file changed, 1 insertion(+)
    git push
      Counting objects: 5, done.
      Delta compression using up to 4 threads.
      Compressing objects: 100% (3/3), done.
      Writing objects: 100% (3/3), 384 bytes, done.
      Total 3 (delta 1), reused 0 (delta 0)
      To https://github.com/iea-annex60/modelica-annex60.git
         25b562c..f8f29c5  updateReadme -> updateReadme

Now, through the web interface, we can make a *Pull Request* to have the
changes merged into the ``master``.

Note that in the first push command, we used
``git push origin updateReadme`` to have the branch pushed to the github
servers.

Once the *Pull Request* is merged into the ``master`` (typically by
Michael), the branch ``updateReadme`` can be deleted on the server and
the local repository by typing

.. code:: bash

    git push origin --delete updateReadme
      To https://github.com/iea-annex60/modelica-annex60.git
       - [deleted]         updateReadme
    git branch -D updateReadme
      Deleted branch updateReadme (was f8f29c5).

