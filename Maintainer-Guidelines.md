# Merging pull requests

Pull requests should not be rebased (as this would rewrite git's history) but merged with the the latest master and merge as a none fast-forward merge into master.
For example, to merge a pull request fix-xy from http://github.com/cboehme/metafacture-core the following git commands should be used:
```
# Bring master up-to-date:
git checkout master
git fetch
git rebase
# Fetch pull request:
git fetch http://github.com/cboehme/metafacture-core.git +fix-xy:cboehme-fix-xy
git checkout cboehme-fix-xy
# Merge master:
git merge master
# Run test cases, check commit, add fixup commits ...
# Merge into master
git checkout master
git merge --no-ff cboehme-fix-xy
```
The commit message of the merge command should follow this format:
```
Merge pull-request #PULLREQUEST-ID from cboehme/fix-xy
```
# Quality checking by Sonarqube

The code is quality-checked by sonarqube. The [result is uploaded to sonarcloud.io](https://sonarcloud.io/dashboard?id=org.metafacture%3Ametafacture-core). For identifying the travis variable `SONARCLOUD_TOKEN` is used.

# Making a release
*Release candidates should be tested by different people before releasing!*

It's good habit to use semantic versioning in release numbers `A`.`B`.`C`, i.e. increase `A` when it's a major release breaking backward compatibility; increase `B` when it got new features; increase `C` indicating bug-fixes.

The following commands trigger a release build.

 1. Create a signed tag:
    ```
    git tag -s metafacture-core-A.B.C
    ```
 1. When prompted, add a sensible commit message. For instance, something like:
    ```
    Publish first release of the Metafacture A line
    ```
 1. Optionally, you can now test the build locally by invoking a gradle target:
    ```
    ./gradlew assemble
    ```
 1. Finally, push the new tag to GitHub to trigger the actual release build:
    ```
    git push --follow-tags metafacture-core-A.B.C
    ```

## Sonatype -> Maven Central
Upload archives to sonatype (where they can be released to Maven Central) 
 1. Make sure to have a clean directory (otherwise only a SNAPSHOT will be build):
    ```
    git status
    ```
 1. You need a `gradle.properties` in the root directory that looks like this:
    ```
    signing.gnupg.executable=gpg  
    signing.gnupg.useLegacyGpg=true  
    signing.gnupg.homeDir=$e.g."~/.gnupg"  
    signing.gnupg.keyName=$yourKeyName  
    signing.gnupg.passphrase=$keysPassphrase  
    releaseRepositoryUrl=https://oss.sonatype.org/service/local/staging/deploy/maven2/  
    releaseRepositoryUser=$yourSonatypeUsername  
    releaseRepositoryPassword=$yourSonatypePassword 
    ``` 

 1. Create a release branch
    ```
    git co -b releases/metafacture-core
    ```

 1. Let the release be build, signed and uploaded:
    ```
    ./gradlew clean; ./gradlew install; ./gradlew uploadArchives
    ```

 1. Finally, go to oss.sonatype.org , check the `Staging Repositories` when it's finished, click on `Close` and if everything is good on `Release`.

