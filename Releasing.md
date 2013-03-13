# Releasing

## 0. Prepare

If you belong to the (very small) group of people with a localized Git version, do this to work around [MRELEASE-812](http://jira.codehaus.org/browse/MRELEASE-812):

    $ export LANG=C

## 1. Update everything

    $ git checkout master
    $ git fetch --all
    $ git merge origin/master
    $ git merge upstream/master

## 2. Create a release branch

    $ git checkout -b release

## 3. Start AS7 for the integration tests

## 4. Do the release

    $ mvn clean release:clean
    $ mvn -PJBOSS_AS_REMOTE_7.X release:prepare
    
    What is the release version for "rewrite-parent"?          <---- Release version
    What is SCM release tag or label for "rewrite-parent"?     <---- Just confirm the tag name
    What is the new development version for "rewrite-parent"?  <---- Next SNAPSHOT version
    
    $ mvn -PJBOSS_AS_REMOTE_7.X release:perform

## 5. Sonatype OSS

* Close repository
* Check that everything looks good
* Release!

## 6. Generate distribution and javadocs (untested)

    $ git checkout 2.0.0.Alpha4
    $ mvn clean install javadoc:aggregate

Result:
* `target/site/apidocs`
* `distribution/target/*.zip`

## 7. Merge back to master

    $ git checkout master
    $ git merge release
    $ git branch -d release
    $ git push upstream
    $ git push upstream --tags