## Background

Enabling [MFA Delete](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html) prevents accidental deletion of objects from the bucket.

The steps here follow a blog post on [How to Enable MFA Delete](https://blog.searce.com/how-to-enable-mfa-delete-s3-bucket-feature-ad3abb965301)

## Requirements

1. Access to the root account. Only the root account can enable/disable MFA delete on a bucket.
2. MFA is enabled for the root account.
3. User enabling the feature should have access to the MFA device.
4. Versioning enabled for the bucket.

## Steps to enable MFA Delete

1. Log into the root account in AWS.
2. Get the ARN of the MFA associated with the root account.
3. Enable MFA delete on the S3 bucket.

Run the following CLI command, using the credentials of the root account:
```
aws s3api put-bucket-versioning --bucket <bucket_name> --versioning-configuration Status=Enabled,MFADelete=Enabled --mfa "<MFA_ARN> <MFA_code>"
```

3. Test that MFA delete has been enabled. To do that, upload a file (e.g. a text file) to the bucket and then delete the file. Because the bucket is versioned, the file is not permanently deleted, it had just been attached a delete marker. Permanently delete the file by toggling "show versions, selecting the deleted test file and delete it. You should not be able to delete the file via the console. To permanently delete the file, you will have to do so via the command line or by disabling MFA delete on the bucket before deleting the file. 

## Deleting file on a bucket configured with MFA Delete

Run the following command to delete objects in a bucket with MFA delete enabled. You will have to e

1. Get the version id of the object that is deleted.

```
aws s3api list-object-versions --bucket <bucket_name> --prefix <object_prefix>`
```

2. Delete the object version:

```
aws s3api delete-object --bucket <bucket_name> --version-id <version_id> --key <object_key> --mfa “<MFA_ARN> <MFA_code>”`
```

Alternatively, you can disable MFA delete on a bucket to allow for object deletion without MFA.

## Disabling MFA Delete

To disable MFA delete on the bucket, run

```
aws s3api put-bucket-versioning --bucket mfadeletedemobucket  --versioning-configuration Status=Enabled,MFADelete=Disabled --mfa "<MFA_ARN> <MFA_code>"
```