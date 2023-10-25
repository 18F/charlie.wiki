# Charlie developer documentation > Deploying

## Production

Generally, production deploys are handled automatically when pull requests are
merged to the `main` branch. Manual deployments are possible. Check in the
[#bots](https://app.slack.com/client/T025AQGAN/C02FPFGBG) Slack channel for help
if you need to manually deploy to production.

## Staging

The staging environment connects to the `GSA TTS Testing` Slack. It is also
shut down every night, so if you are using it in active development, you will
need to restart it each morning.

- Ask for assistance in the [#bots](https://app.slack.com/client/T025AQGAN/C02FPFGBG)
  channel.
- Contact an admin of `GSA TTS Testing` Slack about getting added as a user.

### Automated

You can deploy a branch to the staging environment via a GitHub Action. Open the
"[deploy to testing](https://github.com/18F/charlie/actions/workflows/on_dispatch_deploy_test.yml)"
action page. On the right side of the page below the filter search box, click
the button that says "Run workflow." You will be presented with a drop-down of
branches. Select your testing branch and click "Run workflow" to deploy your
branch into the staging environment.

### Manual

If for some reason the automated staging deployments don't meet your needs, you
can also deploy to staging manually.

- Also get added to the `gsa-18f-hubot` org in cloud.gov if you aren't already.
  If you're new to this,
  [get signed up and familiar with cloud.gov here](https://cloud.gov/sign-up/).

After the above is taken care of, use `cf` to login to `cloud.gov` and connect
to the `gsa-18f-hubot` org and select the space as `dev`.

Interaction should look something like this:

```bsh
➜ cf login -a api.fr.cloud.gov  --sso
API endpoint: api.fr.cloud.gov

Temporary Authentication Code (Get one at https://login.fr.cloud.gov/passcode):
Authenticating...
OK


Select an org:
1. gsa-18f-hubot
2. sandbox-gsa

Org (enter to skip): 1
Targeted org gsa-18f-hubot.

Select a space:
1. dev
2. prod
3. staging

Space (enter to skip): 1
Targeted space dev.

API endpoint:   https://api.fr.cloud.gov
API version:    3.107.0
user:           <username>@gsa.gov
org:            gsa-18f-hubot
space:          dev
```

At any point you can make sure you are connected to the right org and space
with:

```bsh
cf target -o gsa-18f-hubot -s dev
```

Next, create the database that Charlie needs. This database is destroyed
nightly to reduce unnecessary operating costs, so if you are deploying
for the first time in a day, you'll need to create it.

```bash
cf create-service aws-rds micro-psql charlie-brain
```

Wait until the database is created before proceeding. You can check the
status of the service creation with:

```bash
cf service charlie-brain | grep "  status:"
```

When it is finished, the status will be `create succeeded`. Finally, to
deploy your development branch on cloud.gov, which makes it available to
test on `GSA TTS Testing` Slack, execute this command:

```bsh
cf push --vars-file ./dev.yml
```

Note: it takes a few minutes for the code to fully build and deploy. The console
should give updates of its progress and exit to a prompt when finished.