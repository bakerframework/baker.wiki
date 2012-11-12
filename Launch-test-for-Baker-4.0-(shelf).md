Baker 4.0 is a big step forward, adding support for shelf (support for multiple publications) and Newsstand (support for Newsstand, background downloads and in the future other Newsstand features). To ensure that the 4.0 release goes well, we'd like to have publishers that test it with us and publish on the App Store, in order to have proof that it gets approved.

## What are the requirements to participate in the launch

1. The magazine must be **free**, at least at the beginning (we don't support In-App Purchase yet)
2. The Hpub of the magazine is ready (or almost ready)
3. A server to host the magazine and the shelf JSON
4. We don't have a release date, but we are trying to release 4.0 before Xmas, so it should be ready ideally by then, but let's chat if you have a different timescale.


## Why Baker needs you

The most important thing, the reason why we need your help, is because we have to be sure that Apple will approve the magazine with the current Baker 4.0 feature set. This means that:

1. Until Baker 4.0 is finalized, you start using it and testing it to tell us if it works. Please mind that there are probably still issues that need to be sorted out, see them here: https://github.com/Simbul/baker/issues?milestone=8&state=open
2. When we complete Baker 4.0, merging it back to `master`, you submit it to the App Store and tell us when it gets approved or if not, which are the reason for rejection.

## Getting started with Baker 4.0

### Part 1, until the shelf branch is ready

1. Contact us to tell you are aiming to be part of the 4.0 launch.
2. Download the current working version from: https://github.com/Simbul/baker/tree/shelf
3. Prepare the [shelf JSON](https://github.com/Simbul/baker/wiki/Newsstand-shelf-JSON) on the server
4. Upload the Hpub magazine on the server
5. Test it. :)
6. If you find any problem, submit it on the Issue Tracker: https://github.com/Simbul/baker/issues?milestone=8&state=open Remember to add it to an existing issue if it's the same problem you're reporting.

### Part 2, when it's ready for release

1. Download the release candidate (will be in `master` at this point)
2. Prepare the [shelf JSON](https://github.com/Simbul/baker/wiki/Newsstand-shelf-JSON) on the server
3. Upload the Hpub magazine on the server
4. Test it. :)
5. **Submit for approval on the Apple App Store** (it's not necessary to make it immediately available, we just need a proof that it passed the Apple approval process).