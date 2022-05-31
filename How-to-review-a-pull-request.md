# How to update a WebKit related component

Unfortunately we dont have a CI what allows the automatization of the build process so this task is something that it has to be done manually during the PR review process.

1. Follow the [How to build](https://github.com/Igalia/balena-browser-wpe#how-to-build) instructions in `balena-browser-wpe` to setup your local build environment but stop before the `build` step
1. Go to the `meta-webkit` layer sources and point the sources to the target commit reference:

   ```sh
   git add remote github git@github.com:Igalia/balena-browser-wpe.git
   git add remote pr git@github.com:ForkedRepo/balena-browser-wpe.git
   git fetch --all
   git checkout pr_branch
   git rebase -i origin/main
   ```

1. Follow the [Testing local images](https://github.com/Igalia/balena-browser-wpe/wiki/Testing-local-images#testing-local-images) 

1. If the tests are satisfactory then **Approve+Rebase+Merge** the Pull Request

# Checklist for the review:

This is not an extensive checklist. The following items are examples of things that could be convenient to check during the Pull Request review process.

* [ ] Check the commit message is semantic
* [ ] Check the commit message contains the `Change-type` label in the body
* [ ] If the PR does a change in the layers or modify the preferred version of some component then check that change is documented in commit message
* [ ] Check the new envars defined are documented in the Readme file
* [ ] ...