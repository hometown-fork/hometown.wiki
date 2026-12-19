# Security patches for v4.0.x, v4.2.x, v4.5.x

On Dec 18 2026 we announced a vulnerability for Hometown that allows remote servers to fetch local-only posts. We provided releases for our officially supported branches at the time, in the [v4.6](https://github.com/hometown-fork/hometown/releases/tag/v4.6.16%2Bhometown-1.3.3) and [v4.7.x](https://github.com/hometown-fork/hometown/releases/tag/v4.7.10%2Bhometown-1.5.0) series.

We ***strongly encourage*** admins to upgrade to at least `v4.6.16+hometown-1.3.3` or `v4.7.10+hometown-1.5.0` in order to take advantage not just of our own security patch, but of upstream security patches from Mastodon that are arriving at an increasing rate due to the overall security environment that is late 2026\.

However, if admins need to continue running a version below v4.6.x, we are providing manual patches.

## Instructions

Update your server to the latest version of your minor release. For example, if you are on a v4.5 version like `v4.5.6+hometown-1.2.0`, please update it to `v4.5.18+hometown-1.2.1` before applying the patch. Your server's version should match the version name of the patch you have downloaded from here. The patches are for versions:

* [v4.0.15+hometown-1.1.1](https://tinysubversions.com/2026-12-hometown-patches/v4_0_15+hometown-1_1_1.patch)  
* [v4.2.17+hometown-1.1.2](https://tinysubversions.com/2026-12-hometown-patches/v4_2_17+hometown-1_1_2.patch)  
* [v4.5.18+hometown-1.2.1](https://tinysubversions.com/2026-12-hometown-patches/v4_5_18+hometown-1_2_1.patch)

Download the appropriate patch for you version to your Hometown root directory and then run

```bash
git apply PATCHNAME.patch
```

Then restart all Mastodon processes. No database migrations or frontend rebuilds are needed.