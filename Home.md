# Gello
:octocat: A self-hosted server for managing Trello cards based on GitHub webhook-events
___

#### Table Of Contents

[Feature Overview](#feature-overview)
  * [Creating a Subscription](#creating-a-subscription)
    * [Autocard](#autocard)
    * [Manual](#manual)
    * [Selecting Your Lists](#selecting-your-lists)
  * [Aggregating Community Contributions](#aggregating-community-contributions)
    * [Issues](#aggregating-community-issues)
    * [Pull Requests](#aggregating-community-pull-requests)

[How it Works](#how-it-works)
  * [GitHub Webhooks](#github-webhooks)
  * [GitHub Events](#github-events)
    * [Pull Request Event](#pull-request-event)
    * [Issue Event](#issue-event)
    * [Pull Request Comment Event](#pull-request-comment-event)
    * [Issue Comment Event](#issue-comment-event)

[Configuration](#configuration)
  * [Configure the Server](#configure-the-server)
    * [GitHub API Token Permissions](#github-api-token)
    * [Trello Configuration](#trello-configuration)

[Development Setup](#development-setup)
  * [macOS Development Setup](#macos-development-setup)

[Deployment](#deployment)
  * [Deploying to Heroku](#deploying-to-heroku)
