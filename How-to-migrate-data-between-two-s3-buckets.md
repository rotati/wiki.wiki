Lets say you have two S3 accounts and you want to move the data from one accounts bucket to another. This is how you can do that.

## Install s3cmd and configure

* Create a tmp user on the current (project-production) bucket with full s3 policy and note the keys for that user
* Run `s3cmd --configure` and use the keys for the tmp user created above
* Set permissions on new (project-production-1) bucket to EVERYONE to list and upload files

## Run the following to copy over the bucket data

Change 'project-production', 'uploads' and 'assets' to the name of your project and buckets as you need.

    s3cmd cp s3://project-production/uploads s3://devatar-production-1/ --recursive --acl-public
    s3cmd cp s3://project-production-assets/assets s3://devatar-production-assets-1/ --recursive --acl-public

## Rename the original bucket to -old & rename the new bucket without the -1

Change 'project-production', 'uploads' and 'assets' to the name of your project and buckets as you need.

    s3cmd mv s3://project-production s3://project-production-old --recursive
    s3cmd mv s3://project-production-1 s3://project-production

Remember to restore the permissions on the new bucket as required.
