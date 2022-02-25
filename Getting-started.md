## About Mollie payments

Install the Mollie Payments for Gambio module, and start accepting
online payments with all major payment methods within minutes. Mollie
supports both domestic and international payments, maximising security,
and reducing your administrative load.

At Mollie you only pay for successful transactions. There are no minimum
or hidden costs, and you can opt out of the contract at any time, free
of obligation. Read more about our pricing model on [Mollie
pricing](https://www.mollie.com/en/pricing/).

## Create a Mollie account

To create a Mollie account, you need the following:

  - Your Chamber of Commerce details

  - Your
    [stakeholder](https://help.mollie.com/hc/en-us/articles/4405750362642)
    details

  - Your website details

  - Your bank account details

  - A photo or scan of your passport, identity card, or residence permit

To process payments through Mollie, you need a Mollie account to
retrieve the API keys used to authorise your Gambio shop. Your Mollie
account also enables you to manage transactions as a backup to Gambio.

To create a Mollie account, follow the steps below.

Gather the information listed in [?xml\_title](#).

Follow the procedure described in the Mollie Knowledge Base article [How
do I create an
account?](https://help.mollie.com/hc/en-us/articles/210709969-How-do-I-create-an-account-)

You have created a Mollie account, and now have access to the API keys
you need to connect Mollie to your Gambio shop.

## Install Mollie

  - Create a Mollie account

  - Find out which Gambio version you're using so that you can download
    the correct Mollie module.

  - Install an FTP client such as Filezilla, Free FTP, Cyberduck, or
    WinSCP.

To install Mollie Payments for Gambio, follow the steps below.

Go to [Mollie-Gambio
releases](https://github.com/mollie/gambio/releases).

Find your Gambio version.

Download the Mollie file under Assets.

Extract the contents of the downloaded file and copy them to the root
directory of your Gambio shop web server , using your FTP client.

Go to Toolkit\> Cache in your Gambio dashboard and clear the following
caches:

  - module

  - output

  - text

Go to Modules\> Modules-Center in your Gambio dashboard.

Select Mollie from the list.

Click Install.

You have installed the Mollie plugin in your Gambio shop.

## Set up API keys

  - [Create a Mollie account](https://www.mollie.com/dashboard/signup)

  - Install the Mollie module

Mollie provides you with a set of [API
keys](https://help.mollie.com/hc/en-us/articles/360023732273-What-is-an-API-key-),
which it uses to identify and authenticate payment requests coming from
your Gambio shop.

  - **Test API key**: This key is available after setting up your Mollie
    account. Use it to simulate payment transactions that test your
    chosen payment methods and payment statuses.

  - **Live API key**: This key is available after Mollie has approved
    your account and is used to process real transactions.

To set up your API keys, follow the steps below.

Log in to your [Mollie
dashboard](https://www.mollie.com/dashboard/login?lang=en).

Go to Developers \> API keys.

Copy the API keys you see there.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Paste the API keys into their respective fields.

[Enable or disable test mode as
appropriate.](#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474)

Click Verify token to confirm that your API keys work.

Click Save changes.

Your are now connected with Mollie and can use Mollie payment methods in
your Gambio shop.