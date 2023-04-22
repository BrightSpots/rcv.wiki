# Creating a new release
1. Merged the PR from `develop` to `master` **using "Create a merge commit" (DO NOT SQUASH AND MERGE)** (note that, as of 2020-12-12, our repo has "Create a merge commit" disabled, so you'll need to temporarily enable it in the settings and then disable it again once the merge is done).
2. [Draft a prerelease](https://github.com/BrightSpots/rcv/releases) using github, making sure to check the "Prerelease" button, and ensuring the tag name follows the proper versioning format (e.g. v1.4.1).
3. Download each of the 3 zip files (Linux, Mac, and Windows), and do a cursory test on each platform.
4. Convert the Prerelease into a Release
5. Merge master to develop to avoid merge conflicts

# Generating list of all error messages
* **bash/ag:** find all logger.[info,warning,severe]: `for type in "info" "warning" "severe"; do ag --nofilename --multiline --ignore src/test "Logger[ ]*.[ ]*$type\([^)]*\);" > logger.$type.txt; done `
* **vim**: remove start-of-line whitespace: `VG50<`
* **vim**: remove CRLF. `:%s/\r//g`
* **vim**: remove double-newlines: `:%s/\n\n/\r/g`
* **vim**: merge multiline logs: `:%s/\([^;]\)\n/\1/g`
* **vim**: remove broken-up strings from multiline logs:  `:%s/"[^"]*+[^"]"//g `
* **vim**: clean up (replace Logger.info with just info:):  `:%s/Logger.\([a-z]*\)(\(.*\));/\1: \2`
* **vim**: remove triple quotes:   `:%s/"""/"/g`
* Manually add in all calls to logErrorWithLocation, which on last inspection, was:
  * severe: "%s must be an integer equal to %d for file source %s", fieldName, lowerBoundary, inputLocation
  * severe: "%s must be an integer from %d to %d for file source %s", fieldName, lowerBoundary, upperBoundary, inputLocation
  * severe: "%s must be an integer equal to %d if supplied for file source %s", fieldName, lowerBoundary, inputLocation
  * severe: "%s must be an integer from %d to %d if supplied for file source %s", fieldName, lowerBoundary, upperBoundary, inputLocation
  * severe: "%s should not be defined for CVR source with provider \"%s\" for file source %s", fieldName, provider, inputLocation
  * severe: "treatBlankAsUndeclaredWriteIn should not be true for CVR source with provider \"%s\"for file source %s", fieldName, provider, inputLocation