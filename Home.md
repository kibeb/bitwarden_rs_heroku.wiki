## My changes and discoveries

### Deployment: More options 

* Repo Settings > Secrets > HEROKU_CREATE_OPTIONS -- use syntax of `heroku create` command [[1](https://devcenter.heroku.com/articles/heroku-cli-commands#heroku-apps-create-app)], e.g. use `--region=eu` to deploy to European region.

### Issues and notes

* Web admin interface saved values don't survive restart, so not persistent -- one must enter [these env variables](https://github.com/dani-garcia/bitwarden_rs/blob/master/.env.template) e.g. into Heroku Dashboard > select an app > Settings > Config Vars.
* Failed first Deploy action followed by Update action creates serious misconfiguration.
* Posibility of deployment just with sqlite db not mentioned in bitwarden_rs_heroku readme.
* [Free full SSL on custom domain](https://stackoverflow.com/a/62111544/13204998) using CloudFlare. Plus forced HTTPS set with CloudFlare's Page Rule. (Would it be possible to at least block access to port 80 by changing config within Heroku?) 

Overal, bitwarden_rs_heroku is AWESOME. :)