# Trouble Shooter
If the following FAQ can't resolve your problems or there are new problem not included, 
 you are welcomed to [raise a issue](https://github.com/EnderQIU/ooi3-remastered/issues/new/choose)
 or check our [Issues Page](https://github.com/EnderQIU/ooi3-remastered/issues).

1. Q: Any *Permission Denied* error:

A: `chown -R www-data:www-data /srv/ooi3-remastered/src/`

2. Q: Got `local.Error: unsupported locale setting`:

A: `export LC_ALL=C`

3. Q: How to use proxy?

A: Set the environment variables: `HTTP_PROXY` or `HTTPS_PROXY` e.g. `export HTTP_PROXY="http://127.0.0.1:1087`.

4. Q: No data caught by POI when start in POI mode using HTTPS?

A: Don't forcefully redirect HTTP to HTTPS because POI can't catch HTTPS data.

5. Got 'Cannot get DMM token, are you in Japan?' while local debugging.

A: Set `FLASK_ENV` to `development` and check `Do not start game` on main page
   to debug HTML pages without login into the game.
   
6. Q: Got `SyntaxError: invalid syntax` when `import tweepy` from tweepy 3.6.0.

A: The tweepy 3.6.0 uses the keyword `async` in Python 3.7. You can use Python 3.6 or former. Or you can replace 
   all `async` variables in tweepy/streaming.py to `_async` or something else.