When releasing a new version of edx-proctoring, we use a process that is very similar to edx-platform. However, since edx-proctoring is a dependent library for edx-platform, there are some differences.

In this repository is a branch called 'release'. The tip of 'release' should always reflect what is current in production.

When wishing to release a new version of edx-proctoring, do:

* Create a release candidate (RC) branch which reflects the anticipated release date (much like edx-platform), e.g. rc/2015-12-08. This should be done off of 'master'.
* On the new RC branch, update the setup.py file to set a python package version number. Typically, it's recommended to upgrade the minor version number up by one. So, for example, if the previous release is 1.2.1, then the next release should be 1.3.0
* Commit and push the edit to setup.py up to origin on the RC branch
* Then git tag the tip of the RC branch with the same version number that is in setup.py: e.g. git tag 1.3.0
* Push tag to origin: git push origin 1.3.0
* Then in edx-platform, create a branch and update the requirements/edx/github.txt file to reflect the new tagged branch. IMPORTANT: Be sure to change both values in the requirements reference:

git+https://github.com/edx/edx-proctoring.git@1.3.0#egg=edx-proctoring==1.3.0

* create a PR of this branch in edx-platform onto edx-platform:master
* Tag someone from DevOps to review the change in requirements/edx/github.txt. They will want to see a git diff between the previously released tag and the planned release tag:

https://github.com/edx/edx-proctoring/compare/1.3.0...1.2.1

* Verify with DevOps that the planned release diffs have acceptable database migrations: i.e. migrations that are safe to apply ahead of pushing code. For example, adding things are generally safe, like new (nullable) columns, new tables, new indexes, etc. Deleting columns/tables are not safe and will need to be done as a separate future migration.
* Once the PR onto edx-platform has been merged, the updated edx-proctoring will be live in production when the normally scheduled release goes.

