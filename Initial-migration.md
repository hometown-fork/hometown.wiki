Hello! This is a guide to help you migrate from Mastodon to Hometown. This guide shows you how to migrate from Mastodon 3.3.0 to Hometown v1.0.5+3.3.0. Right now we are up to date with Mastodon 3.3.0, so make sure you are running Mastodon 3.3.0 before trying this. And please test in a local development environment or a test server first if at all possible.

__RIGHT NOW THIS IS NOT FOR BEGINNERS__. You should be comfortable maintaining Mastodon and updating from one version of Mastodon to another. If you are an instance admin who has upgraded your instance from, say, 2.9.5 up to 3.3.0 over time, you should be familiar with every step of this process.

Assuming you are running Mastodon 3.3.0 (aka you have the `v3.3.0` tag checked out in git and a `git log` shows your most recent commit is `633d175146d6acaf2cc4bfbfcfdee4c85ef20ed1` ), the following should work.

First, triple-check you're on the v3.3.0 tag:

```bash
git describe --tags
```

The output should be:

`v3.3.0`

> If you get an error instead, Mastodon probably isn't installed as a Git repo. This can happen if you install Mastodon via downloading a ZIP of the source, or you use something that does that, like Yunohost. Hometown only supports a git-based Mastodon installation.

Next, add the Hometown Github repo as a remote called `hometown` and make a branch off of `v3.3.0` for your new modified installation. Then, switch to that new branch, which right now is identical to 3.3.0.

```bash
git remote add hometown https://github.com/hometown-fork/hometown.git
git branch hometown-v1.0.5+3.3.0
git checkout hometown-v1.0.5+3.3.0
```

The next thing we do is fetch and merge the `v1.0.5+3.3.0` tag from the Hometown Github repo and merge it into our current branch.

```bash
git fetch hometown
git merge v1.0.5+3.3.0
```

Now we need to run a database migration (replace "production" with your appropriate environment variable):

```bash
RAILS_ENV=production bundle exec rails db:migrate
```

This adds some new fields to the statuses table in the database, like one called `activity_pub_type`, which keeps track of whether a given status in the database is an `Article` or a standard `Note`.

Next precompile your static assets:

```bash
RAILS_ENV=production bundle exec rails assets:precompile
```

And restart your Mastodon services. That should be everything! You can tell if it's working (aside from lack of error messages) if you see a message in the "getting started" footer linking to the Hometown source code.
```