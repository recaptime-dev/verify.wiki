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
    * [Vercel (Zeit NOW)](Deployment#vercel)

## Contributing

Our wiki is open to anyone who willing to make the docs better, not
worse. By contributing to the docs, you agree that we might remove
content that against our policoes (e.g. spam and abuse).

### Writing docs wthin the repo

The `docs` directory in the repo is an submodule to our wiki repo
(in GitHub, its `git@github.com:OWNER/REPO-HERE.wiki.git` (we speak
SSH, but we configured to use HTTPS by default for hoomans like
you, unless you told Git to do so otherwise, [see Andrei Jiroh's config][ajhalili2006-dotifles]
on how he did it.

[ajhalili2006-dotfiles]: https://github.com/AndreiJirohHaliliDev2006/dotfiles/blob/8a2f5e6ebae512a911eb9359fbb30d9bb756aeb1/gitconfig/termux#L21

1. Clone the repo, as usual.
2. Navigate into it, then do `git submodule init` and do `cd docs`.
3. Profit! Happy editing!

