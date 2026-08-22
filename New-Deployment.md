# Prerequesites

## Jacksum for Windows

Jacksum for Windows must be ready, the deploy script downloads the .exe and extracts everything we need.

## Clone the repo

git clone http://github.com/jonelo/jacksum-for-linux.git

## Review and update the docs in the repo

Update docs/release_notes.txt, docs/readme.txt, docs/readme_de.txt

## Update the scripts in src/

Update the environment variables in the header of src/deploy.sh
Udate src/jacksum-for-linux.sh - especially the environment variables and the copyright year (twice in the code)

# Build the .tar.gz

cd src
./deploy.sh
=> /tmp/jacksum-*-for-linux*.tar.gz

# Test it

Extracted file are already in /tmp/jacksum-for-linux/

# Commit and release it

Make a new release.