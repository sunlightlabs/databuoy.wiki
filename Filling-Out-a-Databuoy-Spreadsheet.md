To use Databuoy effectively, you need to fill out a spreadsheet with specifically named columns. This guide shows you how to do that.

## Getting a Starter Spreadsheet

The best way to set up a Databuoy-compatible spreadsheet is to visit our [example spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0) and then copy it (click 'file', then select 'make a copy'). From there, you can just start editing the spreadsheet. Replace the sample data with real stuff, and things should work.

Note: if you plan to use Google Sheets to store your own data, you'll need to [make it public](#). 

## How To Fill Out The Spreadsheet

Each row in the spreadsheet contains descriptive information about a dataset (but does not contain the data itself). For each dataset — "Zoning Applications", for example — just fill out a row in the spreadsheet.

### Mandatory, Sometimes-Mandatory, and Non-Mandatory Fields

This is a big spreadsheet and you may be wondering which of the columns you need to fill out. The spreadsheet is color-coded to help you with that:

| Column Header Color | Column Requirements     |
| ------------------- | ----------------------- |
| Purple              | Mandatory               |
| Red                 | Mandatory if applicable |
| Blue                | Not mandatory           |

Supply as much data per row as you want, but make sure that the purple columns are filled in. Databuoy makes no attempt to validate the spreadsheet against the metadata schema, and (beyond color coding) won't help you if you're looking to make sure that you're including the right fields.

### What Is A Distribution And What Are These Distribution:* Columns?

In the schema, _distributions_ contain information about accessing actual data (as opposed to information about an index page that links out to the data or something like that). They're where you'll find a _direct download link_ to a particular dataset. You can supply information about a single distribution in one standard row of the spreadsheet by filling out the columns with headers prefixed by *distribution:*.

### Handling Multiple Distributions

There may be a case in which you have the same data in multiple forms; that is, two distributions of the same dataset. For example, you could have the same list of potholes in `.xslx` and `.csv` formats. If you want both of these distributions available in Databuoy, simply fill out one row as normal, then fill out _only the distribution columns_ of the next row. See the "Pothole Complaints" entries in the [sample spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0) for an example of how to do this ([here's how multiple distributions will look online](http://localhost:8000/index.html?id=Department%20of%20Transportation-oinweru-779)).

## What Are All These Columns

The spreadsheet asks for certain types of information about each dataset ("[metadata](https://simple.wikipedia.org/wiki/Metadata)"), which are detailed in [Project Open Data Metadata Schema (v1.1)](https://project-open-data.cio.gov/v1.1/schema/). The spreadsheet contains short explanatory blurbs from that schema, but you may need to reference the real deal from time to time. 

Note: Databuoy does not _fully_ implement the 1.1 schema, but it comes close.

### Multiple distribution

Although this example spreadsheet is hosted by Google, you can also download it and then manipulate it in Excel, Numbers, LibreOffice, or any other spreadsheet program. Using a Google Sheets version gives you nice colors, tooltips, and validation, though.