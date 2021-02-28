## Introduction
If you are working on blog posts, store items, or download distributions, you **DO NOT** need to install anything.  All manangement of those items is done via the Netlify CMS.  If you are just going to change the featured add-ons, you can likely do that with just a text editor and the Github repo for the site. So you wouldn't need to do any of the steps below either.  Please see the section on editing pages for more information.

## Installing GatsbyJS

While technically it is possible to edit many of the pages with just a text editor, installing GatsbyJS locally allows you to preview how the page will look in your web browser.  To install GatsbyJS (and NodeJS), please follow these instructions:

https://www.gatsbyjs.com/docs/tutorial/part-zero/

**NOTE:** The Gatsby instructions talk about installing and setting a particular version of Node. The primary developer of the new site used Node 14.9.0. It might not matter if you have an existing version that is slightly different than that, but if you're installing from scratch, it's probably worth using that version as the default.

## Getting the Kodi-TV Site Code

The kodi-tv site code is all in this repo.  You either need to use `git` from the command line or a desktop client of some sort to get the repo on your local machine.  Once you can that, from a command line, `cd` into the directory and run `npm install`. That will install and needed dependencies so that you can run GatsbyJS to preview the site.

## Setting Up Some Local Environment Variables

**You may skip this section unless you need to work on the donor wall, the Stripe donation form, or the Paypal donation form.**

You will need to create some environment variables for things to work properly.  To create those environment variables, you need to add a file called `.env.development` in the root of the kodi-tv directory.  Because this file contains sensitive API keys, it is ignored by git and will not be uploaded to the repo.  You will need the following in the file:

```
AWS_ID=<see team OnePassword>
AWS_KEY=<see team OnePassword>
AWS_DBNAME=donations-dev
GATSBY_PAYPAL_URL=https://www.sandbox.paypal.com/cgi-bin/webscr
GATSBY_STRIPE_APIKEY=<see team OnePassword>
GATSBY_SITEURL=https://kodi-tv.netlify.app
```
If you do not have access to the Team OnePassword where the kodi-tv API keys are stored, please post something in the Slack **#website** channel.

## Running GatsbyJS

You should now be able to type `gatsby develop` from the kodi-tv directory. If all goes well, at the end there will be a message with a URL you can use on your local machine to see the version of the site on your machine.  For the most part, changes you make will be reflected immediately. Sometimes you do have to restart the development server.  To do that, type `CNTL-C` in your command line window and then start the development environment again using `gatsby develop`.

In some cases, Gatsby may fail to run because the executable can't be found in the path.  If you don't want to fix that, you can try using `npm run develop` instead. That takes longer to run, but it does work as an alternative.