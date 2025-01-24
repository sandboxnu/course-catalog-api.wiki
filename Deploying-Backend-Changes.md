
#Deploying Backend Changes

Steps to deploy backend changes merged into master from your machine

Open Dockerfile from VSCode
Create docker image of current codebase and push that to aws with the staging tag using 2 scripts. 
Play with staging. Then run script to add prod tag to the staging image.

Scripts:
push-image 
Don’t run from aws folder, go to main/home folder and then run
For ppl w/ non-intel chip → In the push-image script where it says docker rebuild, add parameter ‘--platform linux/amd64’ at line 8
After running, do ‘git restore .’ to delete that we previously added if applicable
Redeploy staging
If we see a “Check AWS Console for logs” message, then something prob went wrong
You’ll know redeploy ran correctly if we see a ‘prisma loaded’ message in the logs

Then go to staging url & check things are working as expected.
Go to ./infrastructure/aws/ and redeploy prod

In aws
Search ‘EC2’ > instances > select ‘Course Catalog’
Change instance type to T3 large
Right click > start instance

Then ssh into jumphost

As an extra step, whenever doing something with jumphost, make sure to update to the correct ip at ‘Hostname ##.##...’ in config file

Public IPv4 address is the one you want (Details > Public IPv4 address)

In jumphost, do ‘cd course-catalog-api’ then run git pull
