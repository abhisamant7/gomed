## Nomi Services Layer 

Is a monorepo based on Bazel, which support a variety of programming languages.

# Prerequisites

- Install [Bazel](https://www.bazel.build/)
- Install Go 1.13 or higher
- jq for JSON parsing

# First Time Setup

Run `./tools/repo/setup_repo.sh` to initialize your environment to the repo.  As we add new capabilities, you 
may need to rerun this script, as it creates items required for your environment.

# After Branch Changes

With frequent changes between branches, it can be hard to keep your environment in-sync with the repo, since it is a 
polyglot monorepo.  There is a script designed to help. 
 
Run `tools/repo/update_repo.sh` will update your environment to reflect changes in the repo.  This script does not 
create new environment items, it just configures them.   

# External Dependencies

See [Dependencies.md](docs/Dependencies.md)

# Running Locally

See [RunningLocally.md](docs/RunningLocally.md)

# Adding Services

See [AddingServices.md](docs/AddingServices.md)

# Unit and Integration testing

See [UnitAndIntegrationTesting.md](docs/UnitAndIntegrationTesting.md)

# Build

See [Build.md](docs/Build.md)

# Migrations

See [Migrations.md](docs/Migrations.md)

# Swagger

See [Swagger.md](docs/Swagger.md)

# Running in Windows

See [Windows.md](docs/Windows.md)

#Guidance

See [Guidance.md](docs/Guidance.md)

#GitHub Actions

See [GitHubActions.md](docs/GitHubActions.md)
