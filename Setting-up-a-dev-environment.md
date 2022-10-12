# Install venv
# Installing dependencies
# Installing pre-commit hook

# Installing postgresql

# Providing required env vars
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