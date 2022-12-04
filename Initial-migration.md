Hello! This is a guide to help you migrate from Mastodon to Hometown. This guide shows you how to migrate from Mastodon `v3.5.5` to Hometown `v3.5.5+hometown-1.08`. Right now we are up to date with Mastodon 3.5.5, so __make sure you are running Mastodon 3.5.5 before trying this__. There are [Mastodon installation instructions here](https://docs.joinmastodon.org/user/run-your-own/). And please test in a local development environment or a test server first if at all possible.

__THIS IS NOT FOR BEGINNERS__. You should be comfortable maintaining Mastodon and updating from one version of Mastodon to another. If you are an instance admin who has upgraded your instance from, say, 2.9.5 up to 3.5.5 over time, you should be familiar with every step of this process.

Assuming you are running Mastodon 3.5.5 (aka you have the `v3.5.5` tag checked out in git and a `git log` shows your most recent commit is `696f7b360882e71ff45b6ddafc8eea17184a0f31`), the following should work.

First, triple-check you're on the v3.5.5 tag:

```bash
git describe --tags
```

The output should be:

`v3.5.5`

> If you get an error instead, Mastodon probably isn't installed as a Git repo. This can happen if you install Mastodon via downloading a ZIP of the source, or you use something that does that, like Yunohost. Hometown only supports a git-based Mastodon installation.

Next, add the Hometown Github repo as a remote called `hometown` and make a branch off of `v3.5.5` for your new modified installation. Then, switch to that new branch, which right now is identical to 3.5.5.

```bash
git remote add hometown https://github.com/hometown-fork/hometown.git
git branch hometown-v1.0.8
git checkout hometown-v1.0.8
```

The next thing we do is fetch and merge the `v3.5.5+hometown-1.0.8` tag from the Hometown Github repo and merge it into our current branch.

```bash
git fetch hometown
git merge v3.5.5+hometown-1.0.8
```

Now we need to run `bundle install` again, and then a database migration (replace "production" with your appropriate environment variable):

```bash
bundle install
RAILS_ENV=production bundle exec rails db:migrate
```

This adds some new fields to the statuses table in the database, like one called `activity_pub_type`, which keeps track of whether a given status in the database is an `Article` or a standard `Note`.

Next precompile your static assets:

```bash
RAILS_ENV=production bundle exec rails assets:precompile
```

And restart your Mastodon services. That should be everything! You can tell if it's working (aside from lack of error messages) if you see a message in the "getting started" footer linking to the Hometown source code:

![image](https://user-images.githubusercontent.com/266454/205508667-306db83b-0916-459a-8537-890f52852bc1.png)
