# NB: THIS IS A WORK-IN-PROGRESS

## Running Nightscout on AWS: What you should know

This guide will take you step-by-step throught he process of installing and configuring Nightscout on AWS. 

AWS is, in our opinion, a good public cloud option. AWS is relatively reliable and well understood. Additionally, the configurations that form this project include sane defaults that should minimize security risks. Finally, because all the code used to run Nightscout on AWS is public, it makes it easier to audit, modify and update over time. 

It might seem daunting at first, but there really are just a few pieces of the puzzle that fit together:

- GitHub: where you store the code and configuration that defines, or more appropriately *describes*, how your Nightscout is configured
- AWS: basically the data center where your copy of Nightscout will run (or be served)
- Terraform Cloud: is how you take the description of your Nightscout configuration (in GitHub) and turn it into a working service in AWS.

[To do: flowchart / graphic of how this all ties together]

### Before getting started

- [Have a good look at the Nightscout documentation](https://nightscout.github.io). Read as much as you can beforehand. It's ok if some technical aspects of running Nightscout escape you. This guide is built with a bit of a [cargo-cult](https://en.wikipedia.org/wiki/Cargo_cult) approach in mind; do the steps, sequentially, and you should be ok. 

### What you'll need

- A credit card (for AWS). See [more about costs here](./faq).
- A valid email address
- A phone number that can receive SMS messages (text messages)
- 1 hour to go through these steps. You don't need to go over them before you start, but do go step by step. 

### The links you'll need, in one place

The guide is designed to be followed step by step, but here are the links you're going to need all in once place:
- [GitHub sign-up](https://github.com/signup)
- [Nightscout as Code for AWS project (Repository)](https://github.com/pkolyvas/nightscout-as-code)
- [AWS sign-up](https://portal.aws.amazon.com/billing/signup#/start/email)
- [AWS console login](console.aws.amazon.com)
- Terraform Cloud sign-up
- Terraform cloud login

### Video Howto

We've also got a video walkthough of this guide. They go well together, but you should easily be able to use either one.
<kbd>
[![Nightscout on AWS Video Walkthrough](https://img.youtube.com/vi/0g-eQ6stSDo/0.jpg)](https://www.youtube.com/watch?v=0g-eQ6stSDo)
</kbd>

### Other things that are nice to have

- Use of a password manager is *strongly* recommended. Popular options are [BitWarden](https://bitwarden.com), [LastPass](https://www.lastpass.com), [Keepass (and its many variants)](https://keepass.info/download.html) among others. Your web browser also probably has one built in. Please use it. You really don't want this stuff lying around or forgotten. Besides, if you're not using a password manager already, you'll find it a lifesaver later on down the road when you can't remember `that important thing you need right now`.

### What else you should know

You pretty much can't break anything. One of the big benefits of using Terraform to do the deployment (and many other [IaC](https://en.wikipedia.org/wiki/Infrastructure_as_code) tools) is that you can just wipe the slate clean and start again easily. So if it feels like things are going off the rails, take a breath, and it'll be ok.

So, as you progress here, don't worry if you feel like you made a mistake, or missed something. Sometimes, the problem is with the instructions, or the websites you're trying to use—so don't be shy about suggesting an edit to this guide.

Which brings us to the last of the housekeeping....

### Getting Help

For help with Nightscout, please follow the information in the [Nightscout guide](https://nightscout.github.io/#who-can-help-me).

Additionally, for Nightscout, the [developer community Discord](https://discord.gg/zg7CvCQ) is very active and a great resource for all things T1 + technology. However, do make sure you've [read the written Nightscout documentation](https://nightscout.github.io) first as you'll likely be pointed back there if it's clear you haven't.

For help with this project, please start a new discussion thread here, or, find us on the developer community discord linked in the previous paragraph. 

And now, let's do this.

***

## Step 1: Sign up for a Github Account

We're going to use GitHub to store your copy of the project. So let's do it. 

[Let's sign-up for GitHub](https://github.com/signup).

Once you have your shiny new GitHub account, and you're logged in, you can move on to step 2. 

## Step 2: Fork the Nightscout-as-Code for AWS project

Forking is where you make a copy of the code you're going to run. Unlike a simple "copy" however, a fork retains a link to the original project, making it easier for you to keep your personal copy up to date. We'll save that for another guide, however. 

Now that you're logged into GitHub, visit the [Nightscout-as-Code project](https://github.com/pkolyvas/nightscout-as-code) and hit the fork button!

<kbd>
<img width="981" alt="nac_fork-project" src="https://user-images.githubusercontent.com/43178667/187680516-2de949e8-c8ea-4dd2-a986-65e6252162df.png">   
</kbd>

Next you'll see a screen to **Create a new fork**. The default settings are just about right for most users of this guide. Click on the **Create fork** button.

<kbd>
<img width="981" alt="nac_create_fork_form" src="https://user-images.githubusercontent.com/43178667/187680821-fac43e30-ecbe-4283-9c11-48a220d6d51e.png">
</kbd>

You should now have your very own fork (or copy) of the project. We're done with Step 2!

## Step 3: Sign up for an AWS account

Next we need to **[create an AWS account](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html?nc2=h_ct&src=header_signup)**. 

AWS is the [public cloud](https://en.wikipedia.org/wiki/Cloud_computing#Public_cloud) where you're going to install and configure Nightscout. The whole [Wikipedia article on cloud computing](https://en.wikipedia.org/wiki/Cloud_computing) is worth a read if you're interested.

AWS isn't free, so you're going to need a credit card, a phone number and more. If this is giving you pause, have a look at the [F.A.Q.](./faq) for what it might cost and more. 

#### Secure your AWS account with Multi-Factor Authentication (Optional, strongly recommend)

#### Step 3.optional.1 - Log into the AWS Console.
actual work.

#### Step 3.optional.2 - Click on your account name in the top right
#### Step 3.optional.3 - Click on "Security credentials" from the drop-down menu
#### Step 3.optional.4 - Click on Multi-factor authentication (MFA)
...[todo]

## Step 4: Register a domain name with AWS   
`Route 53` is the AWS domain management service. We're going to use it to register a domain. It will cost between $10-$50 year depending on which domain you pick. Amazon (AWS) offers `.link` domains for about $5 a year. 

#### 4.1 - Go to the AWS Route 53 page

When you're logged into the AWS Console, type `Route 53` in the search bar at the top and select the `Route 53` service from the results. 

#### 4.2 - Start the domain registration process
<kbd>
<img width="75%" alt="Screen Shot 2022-08-30 at 12 57 52 PM" src="https://user-images.githubusercontent.com/43178667/187486516-18f4f480-eb60-46e7-9597-1ff4c92a28f3.png">
</kbd>

[TODO] Screen shots with steps

**NB** Amazon claims it can take up to three days to register a domain. Our experience is that registration with `.link` domains takes less than 10 minutes on average.

You'll receive a few emails from Amazon once you complete this process. You will need to verify/validate the email address you used when you filled out the Registrant Information form when you were completing the domain name registration process earlier. Simply the click on the link in the email you receive to verify your address.

Once you receive the confirmation message that your domain has been registered, you can proceed to the next steps.

## Step 5: Retrieve AWS credentials (Secret Access Key)

Ok. So this is where the rubber starts to meet the road. These two strings of text that you're going to get in this next step are precious. Very precious. 

![giphy](https://user-images.githubusercontent.com/43178667/187790212-b2247ed1-d1ed-4d70-a5d6-1bc34d608395.gif)

Not to flog a dead horse...

Oh wait, that's exactly what we need to do. Because before we retrieve your AWS keys, it's emprtant to emphasize that these are like you bank credentials. They should be kept safe. If they're compromised (acquired by someone else), you could be the recipient of a massive bill. Why? Because these keys allow you to use services in AWS. AWS is self-serve, meaning you can use as much as you can afford (more or less). 

Part of the insistence here that you need to be careful is that this whole project should be about peace of mind. Nightscout is about peace of mind, and running it shouldn't add any stress to your lives, at least as little as possible. So all of this just to say that you need to keep these "passwords" safe. If you haven't taken the nudge to get a password manager from earlier on in this guide, consider this a second poke.

![flogging a dead horse-like-thing-that-acutally-a-camel](https://user-images.githubusercontent.com/43178667/187823926-17b4f6d0-33fb-4bb4-bcdb-eb2b4b441677.gif)

Alright, let's get to work.

#### Step 6.1 - Log into the AWS Console.
#### Step 6.2 - Click on your account name in the top right
#### Step 6.2 - Click on "Security credentials" from the drop-down menu
#### Step 6.4 - Click on "Users"
#### Step 6.5 - Click on "Add users"
#### Step 6.6 - Give your new user a name & select Access key
#### Step 6.7 - Attach existing policies directly
[todo]
Attach the following policies:

- AmazonEC2FullAccess
- AmazonRoute53FullAccess
- AmazonVPCFullAccess

[Todo] Click next a bunch of times... ;) 
#### Step 6.7 - Copy and store your new Access Key ID and Secret Access Key

[Todo, important]

## Step 6: Sign up for Terraform Cloud

Now it's time to [sign up for a free Terraform Cloud account](https://app.terraform.io/public/signup/account).

## Step 7: Configure Terraform Cloud & Deploy Nightscout!

#### Step 7.1 - Create an organization. 
#### Step 7.2 - Add your AWS credentials by creating a Variable Set.
- Create new variable set, apply to all workspaces
- Create two environment variables (env)
    -  First environment variable
        - In the key field, type (exactly): `AWS_ACCESS_KEY_ID` 
        - In the value field enter your AWS_ACCESS_KEY_ID from Step 6.7 above
        - Click save variable
    - Second environment variable
        - In the key field, type (exactly): `AWS_SECRET_ACCESS_KEY`
        - In the valur field, enter your AWS_SECRET_ACCESS_KEY from Step 6.7
        - CLikc Save variable
    - Click `Save variable set`

#### Step 7.3 - Create your Nightscout workspace
- Click on `Workspaces`
- Click on `New workspace`
- Click on `Version control workflow`
- Select "Github.com" from the GitHub drop-down button
- Connect to you GitHub account to your Terraform Cloud account
- Select the Nightscout-as-Code-AWS repository you forked (copied) in Step 2 
- Click `Create Workspace` and fill in the required values
    - Your domain (from Step 4)
    - Give nightscout a password (`nightscout_api_key`). Save it in your password manager. This will be your Nightscout login password.
    - Enable the nightscout features you want. Some features require additional `variables`. See this guide for more info: [todo].
    - Click `Save variables` when you're done entering the required information.
- Click `Start new plan`
- Click `Start run` (you don't need to give it a reason ;) 

#### Step 7.4 - Deploy Nightscout

Terraform will run and plan your deployment. It will take less than a minute to complete the planning process. Basically it's a final check to make sure everything is ok. If you've followed every step above, you should see the word "Planning" in blue, turn into a the word "Planned" in orange.

- Scroll down to the bottom of the page and click `Confirm & Apply`. 
- Terraform is going to ask you for a comment, you can just click "Confirm Plan" and ignore it. 
- Terraform will deploy Nightscout into your own Virtual Private Cloud in AWS! After about 10 minutes or so, you should see "Applied" in green near the top of the page.
- Your copy of Nightscout will be accessible at the domain you created in Step 4 within a few minutes of Terraform completing its work.

## Step 8 - Log into Nightscouut

Visit your domain and start using Nightscout!

## What's next?

- [Todo] See the guide on configuring additional Nightscout features.
- [Todo] See the guide on upgrading/updating Nightscout via Github fork sync
- [Todo] Further secure my nightcout (advanced)
