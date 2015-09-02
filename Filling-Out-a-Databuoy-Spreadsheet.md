To use Databuoy effectively, you need to fill out a spreadsheet with specifically named columns. This guide shows you how to do that.

## Modifying An Example Spreadsheet

The best way to set up a Databuoy-compatible spreadsheet is to visit our [example spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0) and then copy it (click 'file', then select 'make a copy'). From there, you can just start editing the spreadsheet. You can just replace the example rows with real ones, and things should work.

Note: if you plan to use Google Sheets to store your own data, you'll need to [make it public](#). 

## How To Fill Out The Spreadsheet

Each row in the spreadsheet contains descriptive information about a dataset (but does not contain the dataset itself). For each dataset — "Zoning Applications", for example — just fill out a row in the spreadsheet. If you've already [linked your spreadsheet with Databuoy](https://github.com/sunlightlabs/databuoy/wiki/Setting-up-a-catalog-with-Databuoy-and-Google-Sheets), it should show up on Databuoy immediately. If not, don't worry — you can link your spreadsheet later.

### Mandatory, Sometimes-Mandatory, and Non-Mandatory Fields

The example spreadsheet is color-coded as follows:

| Column Header Color | Column Requirements     |
| ------------------- | ----------------------- |
| Purple              | Mandatory               |
| Red                 | Mandatory if applicable |
| Blue                | Not mandatory           |

Supply as much data as you want, but make sure Databuoy makes no attempt to validate the spreadsheet against the metadata schema, and won't help you if you're looking to make sure that you're including the right fields.*

### Handling Multiple Distributions

There may be a case in which you have the same data in multiple forms. Perhaps you have the same spreadsheet available in `.xslx` and `.csv` formats.

## What Are All These Columns

The spreadsheet asks for certain types of information about each dataset ("[metadata](https://simple.wikipedia.org/wiki/Metadata)"), which are detailed in [Project Open Data Metadata Schema (v1.1)](https://project-open-data.cio.gov/v1.1/schema/). The spreadsheet contains short explanatory blurbs from that schema, but you may need to reference the real deal from time to time. 

Note: Databuoy does not _fully_ implement the 1.1 schema, but it comes close.



In the [example](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0), you can see that there are rows for "Restaurant Cleanliness Grades", "Bad Guy Hideout Locations", "Pothole Complaints", and "Zoning Applications".

### Multiple distribution

Although this example spreadsheet is hosted by Google, you can also download it and then manipulate it in Excel, Numbers, LibreOffice, or any other spreadsheet program. Using a Google Sheets version gives you nice colors, tooltips, and validation, though.