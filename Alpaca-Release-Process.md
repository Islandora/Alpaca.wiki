Adapted from: https://wiki.duraspace.org/display/FF/Fedora+Release+Process

## Verify release privileges

To make sure the release goes smoothly, you should ensure that:
  * You have an account with commit access for Alpaca on GitHub. As a committer, you should already have this level of access.
  * You have an oss.sonatype.org account and have requested to be given permission to publish to the ca.islandora groupId by adding a comment to the [Islandora Sonatype Hosting Ticket](https://issues.sonatype.org/browse/OSSRH-18137)
  * Your maven settings (`~/.m2/settings.xml`) includes the following:
```xml
<settings>
  ...
  <servers>
    ...
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
    <server>
      <id>github</id>
      <username>your-github-id</username>
      <password>your-github-pwd</password>
    </server>
  </servers>
  ...
</settings>
```

## Steps:
* `git clone git clone git@github.com:Islandora-CLAW/Alpaca.git`
* `cd Alpaca`
* `mvn release:clean`
* `mvn release:prepare -DreleaseVersion=$CURR -DdevelopmentVersion=$NEXT -DautoVersionSubmodules=true -DpushChanges=false`
* `rm -rf ~/.m2/repository/ca/islandora`
* `git checkout $REPO-$CURR # detached head state`
* `mvn clean install`
* `git push origin --tags`
* `mvn release:perform -DperformRelease -Dgoals=deploy`
* `mvn site-deploy -DskipTests`
* `git push origin HEAD:master`

## Example:
* `git clone git clone git@github.com:Islandora-CLAW/Alpaca.git`
* `cd Alpaca`
* `mvn release:clean`
* `mvn release:prepare -DreleaseVersion=0.0.1 -DdevelopmentVersion=0.0.2-SNAPSHOT -DautoVersionSubmodules=true -DpushChanges=false`
* `rm -rf ~/.m2/repository/ca/islandora`
* `git co islandora-parent-0.0.1`
* `mvn clean install`
* `git push origin --tags`
* `mvn release:perform -DperformRelease -Dgoals=deploy`
* `mvn site-deploy -DskipTests`
* `git push origin HEAD:master`

## Sonatype

* Login to https://oss.sonatype.org
* Navigate to https://oss.sonatype.org/#stagingRepositories
* Search for 'islandora'
* Click Close, then Refresh, then Release