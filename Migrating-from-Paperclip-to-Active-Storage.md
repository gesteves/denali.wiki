Before doing any of this, make absolutely sure that automatic deploys from Github are disabled in Heroku! I also highly recommend making & downloading a snapshot of the database, and making a backup of the S3 bucket where the photos are stored (you can do this easily from the AWS console by selecting the folders in the bucket, selecting "copy" in the actions menu, creating a new bucket, and selecting "paste" from the actions menu).

# Step 1: Store Paperclip URLs in temporary rows

## Local

```
git checkout tags/active-storage-step-1
bundle exec rails db:migrate
bundle exec rake storage:prepare
```

## Heroku

```
git push -f heroku active-storage-step-1^{}:master
heroku run rails db:migrate
heroku run rake storage:prepare
```

# Step 2: Move files over to Active Storage

## Local

```
git checkout tags/active-storage-step-2
bundle exec rails db:migrate
bundle exec rake storage:migrate
```

## Heroku

```
git push -f heroku active-storage-step-2^{}:master
heroku run rails db:migrate
heroku run:detached rake storage:migrate
```

This will likely take a couple of hours; make a note of the `heroku logs --app APPNAME --dyno run.XXXX` command to keep track of the progress.

# Step 3: Check that everything still works

## Local

```
git checkout tags/active-storage-step-3
```

## Heroku

```
git push -f heroku active-storage-step-3^{}:master
```

If everything is working normally, then Denali should be ready to deploy master as normal.