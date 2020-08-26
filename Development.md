If you want to help us develop our API server, here's the documentation for developers.

## Localhost

* Clone the Git repository onto your machine.
```sh
git clone https://github.com/RecapTime/verify verify.recaptime.tk
```
* Change the working directory to there by using `cd verify.recaptime.tk`
* Install dependencies with `npm i`.
* Run development server with `npx vercel dev`. Edit the files on `api` directory as you wish
* On second terminal session, try sending requests using `curl` (or `wget` if you don't have `sudo` access to install packages). Here's the example:
```bash
# Read the API docs for details.
curl http://localhost:3000/api/status/real-time?content-creator=<insert-name-here>
```

## Gitpod

* Start a new Gitpod workspace by [clicking here](https://gitpod.io/#https://github.com/RecapTime/verify).
* Please wait to finish the workspace image build and dependency installation.
* Run development server with `npx vercel dev`. Edit the files on `api` directory as you wish
* On second terminal session, try sending requests using `curl`. Here's the example:
```bash
# In Gitpod, use http://localhost:3000 as the host.
# Read the API docs for details.
curl http://localhost:3000/api/status/real-time?content-creator=<insert-name-here>
```