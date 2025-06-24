# Contributing to Conduit

There are many ways to contribute to our project: logging bugs, submitting pull requests, reporting issues, and making suggestions.

After cloning and building the repo, check out the [issues list](https://github.com/mcpnow-io/conduit/issues). Issues labeled [help wanted](https://github.com/mcpnow-io/conduit/labels/help%20wanted) are good opportunities to submit a PR. Issues labeled [good first issue](https://github.com/mcpnow-io/conduit/labels/good%20first%20issue) are great candidates if you are new to the codebase. If you are contributing significant changes or if the issue is already assigned to a specific monthly milestone, please discuss your plans with the assignee of the issue before starting work.

# Prerequisites

To download the necessary tools, clone the repository, and install dependencies with pip, you will need network access.

You'll need the following tools:
* Git
* Python 3 with pip and (recommended) virtual environment - venv  
  * Your Python installation may not include all the required utilities. It is recommended to install the setuptools package (`pip install setuptools`); otherwise, you may encounter hard-to-debug errors.
* Docker, if you want to run unittests

## First-Time Setup

After cloning this repository, open your command shell and execute:
```sh
python3 -m venv venv   # Recommended
source venv/bin/activate   # Recommended
pip install -r requirements.txt
pip install -r requirements-dev.txt
pre-commit install
```

## Submitting a Pull Request

```sh
# After adding all files
pre-commit run -a
git commit
git push origin <your_feature_name>
```

Don't forget to [create a pull request](https://github.com/mcpnow-io/conduit/compare) after pushing your changes!

# Running Unittests

To run unittests, you need to install Docker on your environment to run [Phorge](https://we.phorge.it/) in the background.

```sh
cd tests
docker build -t phorge_debug .
docker run -d --rm -p 8080:80 --name phorge_debug phorge_debug
```

The `phorge_debug` container will automatically initialize the Phorge environment, enable username/password authorization, and generate a User API key for the default `admin` user. By default, you can access your locally running Phorge instance at http://127.0.0.1:8080/.

If you want to access Phorge from your browser, modify the `Dockerfile` to append the `--password` argument when calling `./bin/init_phabricator`.

You can retrieve the User API Key by entering the following command:
```sh
docker exec phorge_debug /usr/local/bin/get-api-token.sh
```

After that, you can run unittest locally by this command:
```sh
PHABRICATOR_TOKEN=<api-token> PHABRICATOR_URL=http://127.0.0.1:8080/api/ pytest
```