This guide walks through creating a data catalog with Databuoy and Google Sheets. It assumes no knowledge of software development or version control. By the end, you will have a public, searchable data catalog. The steps are:

1. Create a public Google spreadsheet ("Google Sheet") whose contents you control
2. Make a copy of Databuoy's code for your own use
3. Edit your code's `data_location` file to point to your Google spreadsheet

## Step 1: create a public Google Sheet whose contents you control

Databuoy works by pulling in a data catalog from a spreadsheet, and Google Sheets makes collaborating on spreadsheets very easy (you can also use a [plain old CSV spreadsheet if you prefer](https://github.com/sunlightlabs/databuoy/wiki/Setting-up-a-catalog-with-Databuoy-and-a-CSV)). Here is how to create your own data inventory Google Sheet that will work with Databuoy:

First, [register](https://accounts.google.com/signUp?service=mail) for a Google account, then visit this [example spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0).

Next, copy that [example spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0) into your own Google account:

![dropdown selection](https://api.monosnap.com/rpc/file/download?id=KZ1O59eGNXmr6mbP8Sf2bDxcQK8rUt)
***
Next, publish your Google spreadsheet to the web (from here on out, **this document is public**):

![image](https://api.monosnap.com/rpc/file/download?id=wYQstpMvIEYkmR65NtdoU38Q3P12WV)
***
![image](https://api.monosnap.com/rpc/file/download?id=xrNASMnj9MggE8q2acxcVHMrjy1mFa)

## Step 2: fork the Databuoy repository

Now that you have a public Google spreadsheet, you'll need your own copy of the Databuoy code to show users the data that spreadsheet holds.

First, [join GitHub](https://github.com/join) if you don't have an account. Choose the free plan. **You must confirm your email address; otherwise you'll have to repeat this process**.

Next, visit the [main Databuoy repository](https://github.com/sunlightlabs/databuoy) and click "fork":

![fork image](https://api.monosnap.com/rpc/file/download?id=YuX8yGAHsnGV1dkiBPZcIA0ADVLL4O)

You now have your own copy of the Databuoy code!

## Step 3: Edit your copy of Databuoy's `data_location` file to point to your Google spreadsheet

Now, all that's left to do is hook up your copy of Databuoy to your Google Sheet.

First, click on the `data_location` file:

![pick file](https://api.monosnap.com/rpc/file/download?id=b8PsXPTKwS4Q01VntK5Y4tY4e4GTrJ)
***

Next, click the pencil icon to edit that file:

![pencil icon](https://api.monosnap.com/rpc/file/download?id=DywgUkCBYGgpwNSfg8f7E2BcfTSWP8)
***

Next, _replace_ the Google url in the text area with your spreadsheet's *published* URL (click [here](#) for help finding this), then save your changes by adding a commit message and clicking "Commit changes":

![commit message](https://api.monosnap.com/rpc/file/download?id=hdB0yXoCoVOF8KDL1B0AUyVvplfqSH)

## That's it!

Visit `replace_this_part_with_your_github_username.github.io/databuoy`, and you should see the data from your sample spreadsheet. Try editing one of the sample rows in your Google Sheet and refreshing your Databuoy URL — if the data updates to reflect your sample spreadsheet's data, everything's all set up!

## What's next?

Fill out your spreadsheet with information about your datasets! Click [here](#) for guidance on that front.
