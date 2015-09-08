Downloads JDKs from Oracle and pushes them with read permissions to a S3 bucket that is configured for Website Hosting.

**Prerequisites**
- [S3 Static Website Hosting](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)
- [AWS CLI](https://aws.amazon.com/cli/) 
- AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_DEFAULT_REGION must be [configured](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration)

```ruby
VERSION=8u60
BUILD=b27
jdks=("jdk-$VERSION-macosx-x64.dmg" "jdk-$VERSION-windows-x64.exe"  "jdk-$VERSION-windows-i586.exe" "jdk-$VERSION-linux-x64.tar.gz" "jdk-$VERSION-linux-i586.tar.gz" )
for jdk in "${jdks[@]}"
do
  curl --create-dirs -L --retry 2 --retry-delay 2 --cookie "oraclelicense=accept-securebackup-cookie;gpw_e24=http://edelivery.oracle.com" http://download.oracle.com/otn-pub/java/jdk/$VERSION-$BUILD/$jdk -o $jdk --connect-timeout 30
  aws s3 cp $jdk s3://mybucket/java --grants read=uri=http://acs.amazonaws.com/groups/global/AllUsers
done
```