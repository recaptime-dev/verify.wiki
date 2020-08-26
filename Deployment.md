Want to deploy your own API server like `verify.recaptime.tk`? Sure, we can help you. Read on this article to learn more on how to deploy our own API server.

## Vercel

* [Fork](https://github.com/RecapTime/verify/fork) this repository and clone. Then, change the working directory to your fork that you jsut cloned.
* Install Vercel CLI using `npm i -g vercel`.
* Sign in with `vercel login`.
* Create your first deploy by simply triggering `vercel`. Follow prompts and commit changes.
* Before you push, make sure you do the following first:
    * Run `cat .vercel/project.json` to get your org ID and project ID for the GitHub Actions deployment to work. Copy these values and add it as your
`VERCEL_PROJECT_ID` and `THEPINSTEAM_VERCEL_ORG_ID` (only the upstream repo have access to these values) on your fork's **Secrets** settings.
    * [Generate a new Vercel API token](https://vercel.com/account/tokens) and add it as your `VERCEL_API_TOKEN` encrypted variable on your fork's **Secrets** settings.
    * [Generate a new GitHub personal access token](https://github.com/settings/tokens) and add it as your `PAT_THEPINSTEAM` on your fork's **Secrets** settings. We recommend to use a service account for this. This will generate an commit comment after an successful/failed deployment.
* Run `git push` and wait for the automated deployment to success.

## Other Platforms

Currently, we only support Vercel for now. If you're working on porting to other platforms (Docker, Heroku, Kubernetes), we're always open for PRs. :heart: