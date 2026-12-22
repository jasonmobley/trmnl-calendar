# trmnl-calendar

Updating the ICS calendar URLs used by the lambda requires updating a parameter in SSM:

```shell
aws ssm put-parameter \
  --name /trmnl-calendar/ics-urls \
  --value "your,new,urls,here" \
  --type String \
  --overwrite \
  --region us-east-2
```

Similarly updating the TRMNL webhook URL:

```shell
aws ssm put-parameter \
  --name /trmnl-calendar/webhook-url \
  --value "https://trmnl.com/api/custom_plugins/your-plugin-uuid-here" \
  --type String \
  --overwrite \
  --region us-east-2
```

The Lambda only picks up new parameter values when it is deployed, so redeploy after changing either one:

```shell
gh workflow run deploy.yml --ref main
```

If the deploy fails with `No changes to deploy`, the Lambda still has the old values. Make a small edit to the
function's `Description` in `template.yaml` and push it to force an update.
