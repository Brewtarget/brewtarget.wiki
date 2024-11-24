# Packaging, Uploading and Releasing

## Packaging
The `bt` script does most of the work.  Run `bt package` in the same environment in which you ran the build.

## Build Signing
Windows and Mac want executables to be signed.  We don't have a way to do this for Mac, but, for Windows, we are able to sign binaries courtesy of [SignPath](https://about.signpath.io/).  The details of how this works are explained in comments in https://github.com/Brewtarget/brewtarget/blob/develop/.github/workflows/windows.yml

## Upload to GitHub
_To write_