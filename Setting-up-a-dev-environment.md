# Setup venv
```shell
python3 -m venv .venv
.venv/bin/activate
```

It'll be useful to have some kind of tool to automatically activate and deactivate the venv when you switch into the directory.

# Installing dependencies
```
pip install -r requirements/dev.txt
```

This will install all the required packages for development into the venv.

# Installing pre-commit hook
```
pre-commit install
```

This installs some pre-commit hooks. Currently, it only runs the "check-ast" task so we are sure the program will at least not abort immedately due to syntax errors.

We should probably also add a pre-push hook to run all the unit tests.

# Setup postgresql
```
brew install postgresql@14
#initdb --locale=C -E UTF8 /usr/local/var/postgresql
brew services restart postgresql@14
createdb kengo
```

# Setup glcoud
Download the right package from [link](https://cloud.google.com/sdk/docs/install)

Unpack it into a permenant install directory, then run:
```shell
./google-cloud-sdk/install.sh

gcloud config configurations create kengo-test
gcloud config set project kengo-test-356705             # dev project id
gcloud config set account my-account@example.com        # your account
gcloud config configurations activate kengo-test
```

# Providing required env vars
Use the following as your .env template.

``` Shell
########################
# Postgres Credentials #
########################

pqsql_user=""
pqsql_pass=""
PGSQL_CONNECTION_NAME=""

#######
# Aws #
#######

# Gives the backend access to AWS resources it requires
# Currently, the backend uses SES for sending system emails
aws_access_key=""
aws_access_secret=""
aws_ses_region=""

########################
# Google Cloud Storage #
########################

# Allows the backend to generate signed urls for file upload
# Required for local development only
GOOGLE_APPLICATION_CREDENTIALS=""

# Where the files will be uploaded to
upload_bucket=""


############
# Sendbird #
############

# This is how the app deals with chat at the moment

sendbird_appid=""
sendbird_api_token=""
```
