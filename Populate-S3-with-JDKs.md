Downloads JDKs from Oracle and pushes them with read permissions to a S3 bucket that is configured for Website Hosting.

**Prerequisites**
- [S3 Static Website Hosting](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)
- [AWS CLI](https://aws.amazon.com/cli/) 
- [Configured](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration)
AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_DEFAULT_REGION 

Script for 8u121 or higher (Hash added in 8u121 update):
```ruby
VERSION=8u131
BUILD=b11
HASH=d54c1d3a095b4ff2b6607d096fa80163
jdks=("jdk-$VERSION-macosx-x64.dmg" "jdk-$VERSION-windows-x64.exe"  "jdk-$VERSION-windows-i586.exe" "jdk-$VERSION-linux-x64.tar.gz" "jdk-$VERSION-linux-i586.tar.gz" )
for jdk in "${jdks[@]}"
do
  curl --create-dirs -L --retry 2 --retry-delay 2 --cookie "oraclelicense=accept-securebackup-cookie;gpw_e24=http://edelivery.oracle.com" http://download.oracle.com/otn-pub/java/jdk/$VERSION-$BUILD/$HASH/$jdk -o $jdk --connect-timeout 30
  aws s3 cp $jdk s3://mybucket/java --grants read=uri=http://acs.amazonaws.com/groups/global/AllUsers
done
```

Script for 8u112 or earlier:
```ruby
VERSION=8u112
BUILD=b15
jdks=("jdk-$VERSION-macosx-x64.dmg" "jdk-$VERSION-windows-x64.exe"  "jdk-$VERSION-windows-i586.exe" "jdk-$VERSION-linux-x64.tar.gz" "jdk-$VERSION-linux-i586.tar.gz" )
for jdk in "${jdks[@]}"
do
  curl --create-dirs -L --retry 2 --retry-delay 2 --cookie "oraclelicense=accept-securebackup-cookie;gpw_e24=http://edelivery.oracle.com" http://download.oracle.com/otn-pub/java/jdk/$VERSION-$BUILD/$jdk -o $jdk --connect-timeout 30
  aws s3 cp $jdk s3://mybucket/java --grants read=uri=http://acs.amazonaws.com/groups/global/AllUsers
done
```