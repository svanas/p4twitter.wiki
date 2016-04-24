Welcome to the p4twitter!

## What is p4twitter?

p4twitter is a command-line utility that will publish your Perforce commits to Twitter. Because tweets are text-based posts of up to 140 bytes in length, Twitter is an excellent channel to publish your commits to your target audience.

Click here to download p4twitter (version 2.0 released on October 12, 2010)

## What is Perforce?

[Perforce](http://www.perforce.com/) is a [version control system](http://en.wikipedia.org/wiki/Revision_control).

## What operating systems do you support?

p4twitter is Windows-only.

## How do I set this thing up?

Before p4twitter can "tweet" on your behalf, you need to authorize it (basically, you will need to allow p4twitter to access your Twitter account)

`p4twitter /authorize`

1. a web browser will open automatically
1. enter your Twitter username and password
1. Twitter will "respond" with a PIN
1. enter this PIN into the p4twitter console
1. p4twitter will provide you with your OAuth Access Token (see below)

Note: `p4twitter /authorize` is a one-time procedure. If successful, it will provide you with your OAuth Access Token (see below) and you do not have to execute this again (unless you need to authorize another Twitter account, of course).

## What are the p4twitter command-line parameters?

p4twitter expects the following command-line parameters:

```|--------------------|--------------------------------------------------------------|  
| oauth_token        | your OAuth Access Token                                      |  
| oauth_token_secret | your OAuth Access Token Secret                               |  
| p4user             | your Perforce username (probably Administrator)              |  
| p4passwd           | your Perforce password (probably the Administrator password) |  
|--------------------|--------------------------------------------------------------|```