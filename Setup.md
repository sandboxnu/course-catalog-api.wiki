# Prerequisites/Dependencies

This setup guide tries its best not to assume people have background knowledge, and provides basic setup instructions.

### Terminal

To work on this project, you\'ll need a UNIX-based terminal. Mac/Linux users already have this. Windows users should install WSL, the Windows Subsystem for Linux.

[WSL installation instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Also make sure to [upgrade to version 2](https://docs.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2).

?> **Tip:** We recommend installing [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/install) for a better development experience than the Command Prompt.

### Docker Desktop

- Install [Docker Desktop](https://docs.docker.com/desktop)
- Ensure that `docker-compose` was installed - run `docker-compose --help` in your terminal to check
  - If using Windows, ensure that WSL2 integration is enabled ([WSL integration](https://docs.docker.com/desktop/windows/wsl/))

### Fast Node Manager (fnm)

- Install [FNM](https://github.com/Schniz/fnm) - this helps manage Node versions
  - Don't install anything else yet - we'll do that in a bit

### Source code

- Clone the repo: `git clone https://github.com/sandboxnu/course-catalog-api`
- Change into the repo directory: `cd ./course-catalog-api`
- Switch Node versions: `fnm use`
  - There is a file called `.nvmrc` in the repository, which tells `fnm` which version to use

### Yarn

- `yarn` is our package manager of choice - we use it to manage all of the dependencies we are using for this project.
- Run `npm i -g yarn`
  - If you ever switch Node versions, you'll have to reinstall this (see this [issue](https://github.com/Schniz/fnm/issues/109))

### Github notifications

To make sure that our code gets reviewed promptly, we\'ll enable **Scheduled Reminders** for Github.

You can follow the instructions [here on Github\'s documentation site.](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-membership-in-organizations/managing-your-scheduled-reminders)

Whenever you get assigned as a reviewer for a teammate\'s code, you\'ll be notified on Slack. Don\'t worry if these terms aren\'t familiar yet!

# Cache Setup
?> **Note:** If you're currently on the Northeastern `NUWave` wifi, you can skip this step during setup. However, we highly recommend reading this page!

## What's a cache?

A cache is a locally-stored version of the data we would normally scrape from the Banner API.

## Why use a cache?

This project uses a lot of data, and getting that data takes a long time.

This is further complicated by restrictions that Northeastern imposes on its catalog:

- Requests from outside the campus network (ie. from devices not connected to the `NUWave` network) are throttled
- Responses are relatively slow (perhaps artificially slow)

So, the cache saves us time in development, and also limits our interactions with Northeastern's servers (we don't want to overload them).

## Cache structure

First, some background information on how our cache is structured.

The basic cache structure looks like this:

```
cache
  |
  -- dev_data
     |
     -- v2
  -- requests
```

The `requests` directory contains cached request data. This is automatically handled by our `requests` library.

The `dev_data` directory contains arbitrary data cached by developers. Data can be manually added to this directory throughout our code.

Our caches use a versioning system. We are currently on `v2` of the cache structure, hence the `v2` sub-directory.

## Setup

A cache can be obtained from [our archives](https://github.com/sandboxnu/course-catalog-api-cache). These contain (at the time of writing) all Northeastern semesters accessible on Banner, spanning from 2015 to 2023.

You can `git clone` the repository, and then move one of the cache directories to the `course-catalog-api` directory (so, it'd look something like `course-catalog-api/20XX-XX-cache`. Rename that directory to `cache` (so, `course-catalog-api/cache`).

Now, follow the steps on the **Running the backend** page to populate your database with this cached data.

### Using multiple caches

If you'd like to use the cache of more than one academic year, you can "combine" them. Follow the instructions above for one cache, and ensure that the data is present in your database (ie. follow the steps on the **Running the backend**).

Now, you can delete the `cache` directory, and repeat _both_ steps above. Each time you do so, the new cached data will be added to the existing data - you can "stack" different caches in this manner.

?> **Tip:** For development purposes, we don't recommend "stacking" many caches - it adds unecessary overhead for dev purposes.


# Running the Backend
Now for the fun part - actually running the `course-catalog-api`.

Run these commands in order:

1. `cp template.env .env`
   - This will copy our templated `.env` file for your own use. Some of these environment variables are required for our codebase to work. **Make sure to fill them out!**
1. `yarn install`
   - This command installs all of our dependencies, and it does so locally. In other words, these dependencies are only visible to this project.
1. `yarn dev:docker`
   - This creates two Docker containers for us, which we'll use for running the backend. One is Postgres, a relational database, which we use for storing data. The other is Elasticsearch, which helps us return results for search query.
1. `yarn db:migrate`
   - This does all the setup for our newly-created database, creating all the tables that we need to store our data
1. `yarn db:refresh`
   - This generated a custom Prisma client for our project
   - **Prisma** is an [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) - it allows us to communicate with our database in a Javascript-based fashion, instead of executing raw SQL statements

!> **Important:** If you are not on the Northeasern `NUWave` wifi (or don't want to wait for a scrape \[~30 minutes\]), please read the "Cache structure" page.

5. `yarn scrape`
   - Normally, this command would scrape Northeastern's course catalog for course data.
     - If you have installed the cache (see "Cache structure"), this command will just populate our database with the cached data. No network calls will be made.
     - If not, this will scrape Northeastern's live Banner API.
6. `yarn dev`
   - This command starts our GraphQL API. You should be able to access it at [`localhost:4000`](http://localhost:4000/) to see the GraphQL playground

?> Mac users may get a message along the lines of `Port 5000 already in use`. There's a process called `Control Center` running on that port; it's the AirPlay server. This can be disabled by turning off "AirPlay Receiver" in the "Sharing" System Preference.

