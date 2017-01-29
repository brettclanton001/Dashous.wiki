I didn't feel this was worth checking into the code, because no-one except me needs it.  But my current solution for having the git revision info on the site is a short .sh script to deploy the code and update the ENV var.

./deploy.sh
```shell
hash_name=REVISION
hash=$(git log --pretty=format:'%h' -n 1)
git push heroku master
echo Setting $hash_name to $hash
heroku config:set $hash_name=$hash -a dashous
```

## Reason
I sometimes deploy things that don't change the UI in any way.  I still like to verify when the site is updated with this recent change.  So adding this allows me to confirm when a deploy is live.

I also think it will come in handy for troubleshooting / support issues in the future.  A screenshot of an issue will also tell me exactly what code state caused it.