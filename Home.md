This page describes the steps required to publish a new final release of spin.

This project is released to Maven Central according to the [Maven Central OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html).

### Prerequisites
- JDK 8 is installed, `$JAVA_HOME` is set, and `$JAVA_HOME/bin` is added to your `$PATH`
- Git 2.12+ is installed (e.g. `brew install git`) 
- Maven **3.5+** is installed and `mvn` is available in your `$PATH`
- The `gpg` encryption client is installed and in your path (e.g. `brew install gnupg`).
- You have [both created and distributed your GPG keys](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
- You have [created a Sonatype OSS issues account](https://issues.sonatype.org/secure/Signup!default.jspa)
- You have [created an issue](https://issues.sonatype.org/projects/OSSRH) requesting deploy permissions for the `com.leshazlewood` group id:
  - The `Project` for the Jira issue you create on Sonatype is `Community Support - Open Source Project Repository Hosting (OSSRH)`.
  - The `Issue Type` should be set to `New Project`
  - For the `Summary` field, enter: `requesting deploy rights for com.leshazlewood groupId`
  - The `Group Id` field should be set to `com.leshazlewood`
  - The `Project URL` and `SCM url` fields should both be set to `https://github.com/lhazlewood/spin`
  - The `username` field should be username you created for your Sonatype account
  - To speed things up you could also send an email to Les requesting him to authorize the petition in the issue. Make sure you include the link to the Sonatype Jira issue you created.
  - Note: It can take a few days for your request to be approved.

  - If you do not yet have permissions and you believe you should, [open a GitHub Issue and request it](https://github.com/lhazlewood/spin/issues) and we'll work with Sonatype to grant you those permissions if you should have them.

- You have configured `$HOME/.m2/settings.xml` and added the following profiles:
```xml
<servers>
...
    <server>
      <id>ossrh</id>
      <username>YOUR_OSSRH_USERNAME</username>
      <password>YOUR_OSSRH_PASSWORD</password>
    </server>
...
</servers>
...
<profiles>
	...
	<profile>
	    <id>signature</id>
	    <properties>
	        <gpg.keyname>YOUR_GPG_KEY_NAME</gpg.keyname>
	        <gpg.passphrase>YOUR_GPG_PASSPHRASE</gpg.passphrase>
	    </properties>
	</profile>
	...
</profiles>
```
where `YOUR_GPG_KEY_NAME` is the key name you gave the key when you created it and `YOUR_GPG_PASSPHRASE` is the passphrase you used when you created the key.

**NOTE: adding these lines is a security risk if your `$HOME/.m2/settings.xml` file is readable by anyone other than you! Ensure you've protected that file**, e.g.

```bash
chmod go-rwx $HOME/.m2/settings.xml
```

## Pre Release

*Note*: Occasionally, a minor version release needs to be done after new PRs have been merged to the release branch (e.g. 1.1.x). Follow the instructions [here](#minor-version-release-after-master-merge) to get setup for that.

1. Ensure all changes for the version being released have been represented in the project's top-level `changelog.md` file in a section named after the version, listing the changes associated with the release.  No release should be published without appropriate change log entries!

    The new section should be written in a feature branch and then those changes should be merged into the release branch right before you perform the release.

2. Ensure the project documentation (README.md) has been updated to document all new features and/or fixes. You will need to cut and push a new release of the documentation after you publish the release.

3. Ensure all changes that are to be released (including changelog edits) have been committed to the release branch and that the [Travis CI project status](https://travis-ci.org/lhazlewood/spin) representing those changes reports no errors whatsoever.

## Perform the Release

1. After the above prerequisites have been satisfied and you have performed the pre-release verification, run the following on the command line:
    
    ```bash
    git checkout <release-branch>
    # ensure git status reports no changes:
    git status
    # assuming no reported changes:
    mvn clean
    mvn release:clean
    # assuming no build errors:
    mvn release:prepare
    ```
    
    Enter the release version - should be something like `0.9.0` or `1.0.7`
    Enter the SCM release tag - should be *exactly* the same as the release version. Don't prefix it with `spin-root` or whatever it suggests.
    Enter the next development version:  Should be the next MINOR version.  So if you're releasing 1.2.0, the next dev version should be 1.3.0-SNAPSHOT (not 1.2.1-SNAPSHOT as it will suggest)

    If in doubt, ask Les.
    
    Ok, continuing on.  

2. Assuming the previous build commands did not result in errors:
    ```bash
    mvn release:perform
    ```
    This will build the final versioned artifacts and upload them to the OSSRH repository server in a _staging_ repository.  This is called a _[staged release](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-7a.3.StageaRelease)_ - it is not yet available to the world.

    A staged release is fully 'done' as far as the build process is concerned, but the staged artifacts will not be released to the world in Maven Central until we log in to the repository user interface and manually execute this behavior.

    This is a really nice safety net: if there is any error at all the final versioned artifacts do not 'leak' into Maven Central, where they could be used by end-users.  Only after you've ensured the release was 'clean' and that the artifacts were built as expected, and all is well, then we release the artifacts to the world.

3.  Release the artifacts to the world by [using the Sonatype Nexus UI](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt)

    In practice this really means the following:

    1. Visit [https://oss.sonatype.org](https://oss.sonatype.org/index.html) and login (upper right) using the account you created as a prerequisite.
    2. Access the 'Staging Repositories' menu item on the left
    3. Find the `comleshazlewood-###` entry - usually at the bottom - and check it.
    4. After checking the entry, at the top of the list, you will see a `Close` icon enabled.  Click `Close` and type in a reason (e.g. 'closing for the 0.5.0 release') and then click the `Confirm` button.  'Closing' a repository prevents other artifacts from being added to it.  We've never needed to do that, so closing it immediately is fine.
    5. Wait a little bit, and click the `Refresh` button at the top of the list.  The `comleshazlewood-###` entry should still be checked.
    6. Click the `Release` button and type in a message, e.g 'releasing 0.8.1'.  Ensure the `Automatically Drop` option *is* checked and then click the `Confirm` button.

    After you `Confirm` the `Release`, that's it - the artifacts will be propagated to Maven central.  The sync time usually takes about an hour to make the artifacts available to the world.

## Post Release

Project Documentation update is now fully automated.

### 1. GitHub Tasks

- Close any [milestone](https://github.com/lhazlewood/spin/milestones) that represents the just-released version.

- Add a new [milestone](https://github.com/lhazlewood/spin/milestones) that represents the next version to be released.  Newly created issues can then have easy access to a milestone.

- Create a PR to merge the release branch into master. 

- If necessary, create a branch for the next version (e.g. 1.1.x) from the release tag.