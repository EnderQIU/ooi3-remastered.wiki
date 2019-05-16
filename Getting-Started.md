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

Set the following variables in `config.ini` file, you can get it by copying `config.example.ini`.


REQUIRED: This variable must be set.

| KEY         | VALUE                              |
| :---------- | :--------------------------------- |
| API_VERSION | The newest API version of Kancolle |


You can get the newest API version by watch the request of the 
[official site](http://www.dmm.com/netgame/social/-/gadgets/=/app_id=854854/)
which starts with `index.php` and it contains a parameter named `api_version`.
For now it is `4.3.6.0`. See more in the [About API Version](https://github.com/EnderQIU/ooi3-remastered/wiki/About-API-Version) page.


RECOMMENDED: Following four variables should be set if use the tweets feature.

| KEY                  | VALUE                                      |
| :------------------- | :----------------------------------------- |
| TWITTER_ACCESS_KEY   | Consumer API key for twitter developers    |
| TWITTER_SECRET_KEY   | Consumer API secret for twitter developers |
| TWITTER_ACCESS_TOKEN | Access token for twitter developers        |
| TWITTER_TOKEN_SECRET | Token secret for twitter developers        |


OPTIONAL: Following variables are used for development.

| KEY           | VALUE  | DESCRIPTION                                 | DEFAULT |
| ------------- | ------ | ------------------------------------------- | ------- |
| ENABLE_MINIFY | yes/no | Whether to minify the HTML                  | no      |
| ASSETS_DEBUG  | yes/no | Whether to collect js & css and minify them | no      |

## Setup
1. Clone this repository into your working directory.
```
mkdir ooi3/
cd ooi3/
git clone git@github.com:EnderQIU/ooi3-remastered.git src/
```

2. Setup vertualenv
```
# If not installed
apt-get install python-virtualenv

# Then
virtualenv venv -p python3
source venv/bin/activate
```

3. Install the requirement packages.
```
cd src/
pip install -r requirements.txt
```

4. Install Redis
```
apt-get install redis-server
```

5. Set environment variables (See above).

6. Run flask app.
```
# In src/ dir
flask run
```

See more in [For Developer](https://github.com/EnderQIU/ooi3-remastered/wiki/For-Developer) page if you want to become a contributor.

## Deploy
Please refer to the example configuration files in the [deploy/](https://github.com/EnderQIU/ooi3-remastered/tree/master/deploy) directory of the source code.
