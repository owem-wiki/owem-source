---
title: Contribution Guide
layout: default_title
parent: Supplementary Articles
permalink: /supplementary/contributing
author: Anderson Fuller
email: anderson.fuller@byu.edu
---
In keeping with OWEM's goal, readers are encouraged to submit corrections, suggestions, and additions whenever deficiencies are identified.

# Repositories

The website and source for OWEM are hosted on GitHub. OWEM uses two repositories:

[owem-wiki/owem-source](https://github.com/owem-wiki/owem-source):
* This repository contains all of the plaintext articles and assets. Any edit/addition to an article on OWEM should be made in this repository. To do so, see the [contributing section below](#contributing).

[owem-wiki/owem-wiki.github.io](https://github.com/owem-wiki/owem-wiki.github.io): 
* This repository was created using the [Just the Docs](https://github.com/just-the-docs/just-the-docs) template. It contains all the code necessary to build and deploy the site to [owem-wiki.github.io](https://owem-wiki.github.io). Importantly, it uses [owem-wiki/owem-source](https://github.com/owem-wiki/owem) as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

# Contributing

**Work in progress**

# Building Locally

To preview changes before you commit them, you can build and deploy the site locally.

## First-time Setup

Before doing so, make sure you install the dependencies (if you're using Windows, I personally recommend using WinGet):
* [Git](https://git-scm.com/)
* [Ruby (with DevKit)](https://www.ruby-lang.org/en/documentation/installation/)

If you're using Windows 10/11, you can install both using WinGet by pasting the following in a PowerShell window:
```powershell
winget install Git.Git RubyInstallerTeam.RubyWithDevKit.4.0
```

{: .note-title}
> Note
>
> A system restart may be required after installing these programs.

Some of the following steps may take a few minutes to execute. This is normal.

1. First, clone the repository (make sure to first navigate to a directory you will remember):

    ```shell
    git clone https://github.com/owem-wiki/owem-wiki.github.io.git
    ```

2. Navigate to the folder you just created:
    ```shell
    cd owem-wiki.github.io
    ```

3. Then, install the required gems:
    ```shell
    gem install bundler jekyll
    ```

4. Finally, have Bundler install the other dependencies:
    ```shell
    bundle install
    ```

## Building (after [First-time Setup](#first-time-setup))

1. Navigate to the `owem-wiki.github.io` folder that you cloned earlier

2. Run the following command to build and deploy the site locally:
    ```shell
    bundle exec jekyll serve
    ```

3. Go to [localhost:4000](localhost:4000) to view the site!

Jekyll will automatically update the locally deployed website whenever a change is made to the source files (`.md` files).

This site uses [Just the Docs](https://github.com/just-the-docs/just-the-docs), a documentation theme for [Jekyll](https://jekyllrb.com/).