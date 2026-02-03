# Day 38: Docker File Copy (docker cp)

## What I Built
Copied an encrypted file from the Docker host into a running container without altering its contents.

## What Broke
Initially unsure whether to enter the container or use volume mounts; risk of modifying the encrypted file.

## How I Fixed It
Used the `docker cp` command to safely transfer the file directly from host to container:
`docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/`

## Key Lesson
`docker cp` performs a byte-for-byte copy and is the safest way to move files between host and container without modification.

## Metrics
- Time spent: 25 minutes
- Deployments: 1 success
