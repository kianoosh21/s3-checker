# S3 Checker

Automated AWS S3 bucket security tester. A Bash utility for auditing one or more S3 buckets using unauthenticated (--no-sign-request) AWS CLI calls to verify that public access is blocked.

---

## Features

- Tests list, read, write, ACL, and versioning permissions per bucket
- Clean terminal formatting with graphical separators
- Supports multiple buckets via -f bucket-list.txt
- Detects and offers to install AWS CLI if missing
- Explains exit codes so results are easy to interpret
- Cleans up temporary files automatically

---

## Requirements

- Bash (Linux/macOS)
- AWS CLI v2
- unzip, curl (only needed if AWS CLI auto-install is used)

Note: The script prompts to install AWS CLI if not found.

---

## Installation

1) Save the script as s3-checker in your repo
2) Make it executable:
    chmod +x s3-checker

---

## Usage

Single bucket (stdin):
    echo "my-bucket-name" | ./s3-checker

Single bucket (argument):
    ./s3-checker my-bucket-name

Multiple buckets from a file:
    ./s3-checker -f buckets.txt
Where buckets.txt contains one bucket per line.

Help:
    ./s3-checker -h

---

## What It Does (per bucket)

1) aws s3 ls (ListObjectsV2) with --no-sign-request
2) aws s3api get-object for archive.zip -> ./OUTPUT
3) aws s3 cp to download s3://<bucket>/intigriti.txt
4) aws s3 cp to upload a temporary test file to s3://<bucket>/intigriti-ac5765a7-1337-4543-ab45-1d3c8b468ad3.txt
5) aws s3api get-bucket-acl
6) aws s3api get-object-acl for index.html
7) aws s3api get-bucket-versioning

The script prints each command, leaves two blank lines, then prints the command’s output, followed by a graphical separator.

Generic filenames are used intentionally. If any command succeeds without returning AccessDenied or Forbidden, investigate further.

---

## Interpreting Results

Typical secure responses include:
- AccessDenied
- 403 Forbidden
- Non-zero exit statuses (1 or 254)

Exit code legend:
- 0  → Success (no error). In this context, could indicate public access; investigate.
- 1  → General error (e.g., Forbidden 403, Get/Put failed). Usually indicates secure permissions.
- 254 → AWS CLI service exception (e.g., AccessDenied). Normal for locked buckets.
- 255 → Severe/unexpected failure (network, invalid bucket, etc.). Check inputs and syntax.

Rule of thumb:
- If tests return AccessDenied/Forbidden or exit codes 1/254, the bucket is likely secure.
- If you see 0 (success) for list/read/write, the bucket may be publicly accessible.

---

## Example Output (secure)

    >>> aws s3 ls s3://example-bucket --no-sign-request

    An error occurred (AccessDenied) when calling the ListObjectsV2 operation: Access Denied

    <<< command returned non-zero exit status: 254 >>>

---

## Reference

If a bucket appears exposed, continue with careful validation:

Hacking Misconfigured AWS S3 Buckets – A Complete Guide (Intigriti)
https://www.intigriti.com/researchers/blog/hacking-tools/hacking-misconfigured-aws-s3-buckets-a-complete-guide
