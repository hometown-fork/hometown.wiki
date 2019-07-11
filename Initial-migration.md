Hello! This is a guide to help you migrate from Mastodon to Hometown. Right now we are up to date with Mastodon 2.9.2, so make sure you are running Mastodon 2.9.2 before trying this. And please test in a local development environment or a test server first if at all possible.

__RIGHT NOW THIS IS NOT FOR BEGINNERS__. You should be comfortable maintaining Mastodon and updating from one version of Mastodon to another. If you are an instance admin who has upgraded your instance from, say, 2.5 up to 2.9.2 over time, you should be familiar with every step of this process.

Assuming you are running Mastodon 2.9.2 (aka you have the `v2.9.2` tag checked out in git and a `git log` shows your most recent commit is `66ac1bd063882f5a2f828c1c702089e37f36f217` ), the following should work.

First, triple-check you're on the v2.9.2 tag:

```bash
git describe --tags
```

The output should be:

`v2.9.2`

add the Hometown Github repo as a remote called `hometown` and make a branch off of `v2.9.2` for your new modified installation. Then, switch to that new branch, which right now is identical to 2.9.2.

```bash
git remote add hometown git@github.com:hometown-fork/mastodon.git
git branch hometown-2.9.2
git checkout hometown-2.9.2
```

The next thing we do is pull the new Hometown code from the Hometown Github repo.

```bash
git pull hometown hometown-2.9.2
```

Now we need to run a database migration (replace "production" with your appropriate environment variable):

```bash
RAILS_ENV=production bundle exec rails db:migrate
```

This adds a new field to the statuses table in the database called `activity_pub_type`, which keeps track of whether a given status in the database is an `Article` or a standard `Note`.

Next precompile your static assets:

```bash
RAILS_ENV=production bundle exec rails assets:precompile
```

And restart your Mastodon services. That should be everything! You can tell if it's working (aside from lack of error messages) if you see a message in the "getting started" footer linking to the Hometown source code.
```