* bump version: in PFConstants.h and Backand.podspec
* Build: `rake package:frameworks` (this also updates the version info in various plist files)
* lint podspec local: `pod lib lint` (`--no-clean` to look at the working folder after error)
* lint with repo: `pod spec lint Backand.podspec` (`--fail-fast --no-clean --verbose`)
* push new podspec: `pod trunk push Backand.podspec` 
