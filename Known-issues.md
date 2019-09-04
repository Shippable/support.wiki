This page will list known issues in the Shippable SaaS platform that are currently affecting customers, along with suggested solutions.

## September 4 2019 

**Problem:** I can't see my Bitbucket projects

**Solution:** log out of shippable (https://app.shippable.com/logout) and log back in.  You will need to reauthorize through Bitbucket. Navigate to the "account profile" page and click "sync".


***


**Problem:** My builds for my private Bitbucket repositories are failing

**Solution:** Navigate to the [project settings page](http://docs.shippable.com/platform/management/project/settings/#project-settings) for the failing repository.  Click the "reset all keys" button.

***

**Problem:** My gitRepo resource with a Bitbucket integration is no longer triggering my pipeline

**Solution:** Send an email to support@shippable.com providing your subscription name.  We will send you the public key that needs to be added to the repository in order to restore functionality.

