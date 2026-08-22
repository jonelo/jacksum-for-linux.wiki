# Prerequesites

## Jacksum for Windows

Jacksum for Windows must be ready, the deploy script downloads the latest .exe from GitHub and extracts everything we need (platform independent jar).

# Clone the repo

`git clone http://github.com/jonelo/jacksum-for-linux.git`

# Review and update the docs in the repo

Update `docs/release_notes.txt`, `docs/readme.txt`, `docs/readme_de.txt`

# Update the scripts in src/

- Update the environment variables in the header of `src/deploy.sh`
- Update src/jacksum-for-linux.sh - especially the environment variables and the copyright year (twice in the code)

# Build the .tar.gz

```
cd src
./deploy.sh
```

=> The tarball is in `/tmp/jacksum-*-for-linux*.tar.bz2`

# Test everything

Extracted file are already in `/tmp/jacksum-for-linux/`
Test everything and update the header comment in the script with the actual environment you have been tested with.

# Update REAMDE.md

Update the `README.md` if necessary.

# Commit and release it

Commit changes to the repo and create a new release. In the Release Notes write the changes and the hash values of the uploaded file. Generate the hash values by Jacksum on Linux.
