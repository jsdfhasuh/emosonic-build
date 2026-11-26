# Restore the reviewed Windows unpacker download

Build-only run 45809884713 could not download the previously reviewed Inno Unpacker 2.71.3 release asset. Its GitHub release URL returned 404. The project's source commit `75ded58da3a81c029db4f73ab803b9b4154400e9` contains the original archive at `innounp-2/bin/innounp-2.zip`.

Use the commit-pinned official GitHub URL. Verify both the archive and the executable against the existing SHA-256 values, check that the URL is the only changed policy field, then update the expected policy file fingerprint. Run the existing public tests and the Windows tool setup before dispatching a new build-only run. Verify the resulting manifests against the merged client source and download both packages.
