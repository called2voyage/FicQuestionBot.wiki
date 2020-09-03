# FicQuestionBot

**FicQuestionBot** searches a subreddit for posts that match certain criteria and adds a random comment from a list generated from a user-provided *questions.txt* file.

## Prerequisites

 * Python 3.5+
 * PRAW 6.5+
 * prawutils 1.0.0

## Summary

Specifically, FicQuestionBot was intended to be used with the [Ficiverse](https://old.reddit.com/r/Ficiverse/wiki/welcome) network of subreddits, and it is currently hardcoded for [/r/IAmAFiction](https://old.reddit.com/r/IAmAFiction/).

With that goal in mind, the hard-coded criteria it searches for are posts with the "[Fic]" prefix in their title, or posts containing "AMA" in their title. These posts make up the bulk of contributions to /r/IAmAFiction, and they are the type of post that FicQuestionBot was designed to respond to. These are the character AMAs posted by users looking to hone their characters. FicQuestionBot's main use case is responding to these AMAs with thought-provoking questions to help spur on discussion.

The *questions.txt* file should contain a python-valid list structure with strings the bot will use for commenting, for example: `["What is your occupation?", "Where do you live?", "What's your favorite book?"]`. It should be placed in the directory that you will call the script from.

A *praw.ini* file with necessary configuration for "[bot1]" should also be placed in that directory. For more information, see the PRAW documentation for [praw.ini files](https://praw.readthedocs.io/en/latest/getting_started/configuration/prawini.html).

This manual assumes you have access to the FicQuestionBot app configuration and reddit account, or that you know how to configure your own. If you do not know how to set this up, consult reddit's [API Access wiki](https://www.reddit.com/wiki/api#wiki_read_the_full_api_terms_and_sign_up_for_usage.).