## Creating a Release

1. Ensure the SAF Action has the latest version of the `mitre/saf` node module by manually running a dependabot check if necessary.
   - From the `saf_action` GitHub page, click "Insights" from the top menu bar.
   - Click "Dependency Graph" on the left menu list
   - Click "Dependabot"
   - Click "Last checked X days/hours ago"
   - Click "Check for updates"
2. Wait for the Dependabot check and the "Auto Approve and Merge Dependabot PRs" workflow to complete, building the latest node modules. (This can be seen by clicking the "Actions" option in the top menu.)
3. Ensure you have the most recent commits to `saf_action` (new changes from step 2) locally with `git pull`. 
4. Create a release tag with annotations by doing the following. The annotation will be displayed in the release notes.
   - Add the new release tag (ex tagname: `v1.2.1`) by bumping the semantic version with an annotation. 
     - Ex: `git tag -a -m "Updated SAF CLI version to v1.0.6" <tagname>`
   - If updating to a new major version, skip to next bullet. Otherwise, delete previous major release tag (ex tagname: `v1`) by running 
     - `git push origin :refs/tags/<tagname>`
   - Add the major release tag (ex tagname: `v1`) to reference the latest SAF Action semantic version tag. You can use the same annotation.
     - `git tag -f -a -m "Updated SAF CLI version to v1.0.6" <tagname>`
   - Push the tags to the remote repository. `git push --tags`
5. Release the newly tagged version.
   - Wait for the `draft-release` workflow to complete.
   - Click "Releases"
   - Click on the newly drafted release and click the edit button to edit the draft
   - Check "Publish this release to the GitHub Marketplace"
   - Click "Publish release"
