# Getting-Started
This part of wiki introduces how to deploy the website generally. If you get some trouble,
please see the [FAQ]() part.

## Dependency
- The memory is suggested to be more than 512MB if you switch on the Redis-File-Cache feature.
- Ubuntu 16.04 with bbr. (Recommend but not required, other OS such as the CentOS is ok. BBR can improve a better TCP traffic.)
- Nginx
- Supervisor
- uwsgi
- python 3.5 or higher

## Set the Environment Variables
REQUIRED: Following four environment variables should be set if use the tweets feature.

| KEY                | VALUE                                      |
| :----------------- | :----------------------------------------- |
| ACCESS_KEY         | Consumer API key for twitter developers    |
| SECRET_KEY         | Consumer API secret for twitter developers |
| ACCESS_TOKEN       | Access token for twitter developers        |
| TOKEN_SECRET       | Token secret for twitter developers        |


Optional: Following environment variables are used for enabling some feature.

| KEY           | VALUE  | DESCRIPTION                                 | DEFAULT |
| ------------- | ------ | ------------------------------------------- | ------- |
| ENABLE_MINIFY | yes/no | Whether to minify the HTML                  | no      |
| ASSETS_DEBUG  | yes/no | Whether to collect js & css and minify them | no      |

## Deploy
Please refer to the example configuration files in the [deploy/](https://github.com/EnderQIU/ooi3-remastered/tree/master/deploy) directory of the source code.
