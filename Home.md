Welcome to the documentation for everything about the `verify.recaptime.tk`
Public API and the verification process we're been doing!
As the repository's README says, this is currently **work-in-progress**.

## Table of contents

* [The verification process](Verification-Process)
    * [For content creators](Verification-Process#Content-Creators)
    * [For publishers](Verification-Process#Publishers)
* [Server development](Development)
    * [Local dev](Development#localhost)
    * [Gitpod](Development#gitpod)
* [Deployment](Deployment)
* Appedixes for Cobntributors and Maintainers
    * [YAML Reference](YAML-Reference)
    * [Communitiy Listing Directory](Communities)
    * [Category Listing Directory](Categories)
    * [Glossary](Glosary)

## Contributing

Our wiki is open to anyone who willing to make the docs better, not
worse. By contributing to the docs, you agree that we might remove
content that against our policoes (e.g. spam and abuse).

### Writing docs wthin the repo

The `docs` directory in the repo is an submodule to our wiki repo
(in GitHub, its `git@github.com:RecapTime/verify.wiki.git`) we speak
SSH, but we configured to use HTTPS by default for hoomans like
you, unless you told Git to do so otherwise, [see Andrei Jiroh's config](https://github.com/AndreiJirohHaliliDev2006/dotfiles/blob/main/gitconfig/termux#L21)
on how he did it.

1. Clone the repo, as usual.
2. Navigate into it, then do `git submodule update --init` and do `cd docs`.
3. Profit! Happy editing!
4. Ready to push? Push your commits to be published into the GitHub repo's wiki.
    * Can't push because you need contributor access and want to contribute? Let us know in the issue tracker! You may need to [complete the sign-off process][signoff] and optionally [sign our CLA, based on harmony CLA][cla] for first time contributors. (You can skip the legalese stuff as agreeing to our [Community Code of Conduct][codeofconduct])

[cla]: https://rtapp.tk/oss-cla
[signoff]: https://signoff.rtapp.tk
[codeofconduct]: https://github.com/MadeByThePinsHub/policies/blob/master/CODE_OF_CONDUCT.md
