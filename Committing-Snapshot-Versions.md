When the changes have reached a stage where they are consistent and working they can be published as an interim snapshot. 
This is not a release but makes the current state available to the rest of the team and developers.

To do this you should first do some 'housekeeping' as folows:
* make sure the feature version in feature.xml correctly reflects the plugin version updates that you have made
* make sure the feature history is up to date in feature.properties
* update the copyright property field in feature.properties
* compute dependencies in the feature.xml.
* update the copyright headers of all changed files (you can use the releng 'fix copyrights' tool to do this automatically from the repo)
* Update pof.xml files in the releng project to reflect the version of Eclipse and Rodin that you are targetting.
* Also in pof.xml update the version of the feature to be a SNAPSHOT (not RELEASE)

Commit and push these changes into your fork

Raise a pull request from your forked development branch to the main eventB-soton git repository, 'latest' branch and
select at least one suitable reviewer to approve the changes.


