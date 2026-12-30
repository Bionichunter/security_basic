
```
# AWS CLI — basic enumeration
aws configure                         # set access key/secret if given
aws s3 ls                             # list buckets
aws s3 ls s3://bucket-name --recursive
aws s3 cp s3://bucket-name/file.txt . # download if public

# S3 bucket hunting tools
s3scanner scan --bucket-file buckets.txt
lazys3.rb target

# Manual bucket check via browser/curl
curl https://bucket-name.s3.amazonaws.com/
```