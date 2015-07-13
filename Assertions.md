yes_ship_it applies assertions on the software to be released to check that all artifacts are correctly created and create them if that hasn't happened yet. Here is what the assertions do.

## version

Assert that there is a version defined in the source code and make the version available for other assertions.

Currently the `version` assertion assumes a standard Ruby versioning file at `lib/version.rb`.

The preferred version scheme is [semantic versioning](http://semver.org).

## change_log

Assert that there is a change log present and contains an entry for the asserted version.

The preferred way to maintain a change log is documented in [Keep a CHANGELOG](http://keepachangelog.com/).

## tag

Assert that a tag corresponding to the version is created in the version control system.

## built_gem

Assert that a gem can be built and is present.

## published_gem

Assert that the built gem has been published on [RubyGems.org](https://rubygems.org)

## pushed_tag

Assert that the tag has been pushed to the remote repository.
