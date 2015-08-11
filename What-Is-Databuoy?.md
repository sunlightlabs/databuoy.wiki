Databuoy is a spreadsheet-backed data catalog that anyone can put online for free. It helps organizations compile a machine-readable data inventory while simultaneously creating a public website that presents it. 

With Databuoy, [this spreadsheet](https://docs.google.com/spreadsheets/d/16bk6mScsXWpd-KX80Jn2Qzj1q_vyeFfCQBeWMdBi2nE/edit#gid=0) turns into [this website](http://sunlightlabs.github.io/databuoy/).

### What does it mean that Databuoy is spreadsheet-backed?

Databuoy draws its data from a publicly viewable spreadsheet. Whenever that spreadsheet is updated, the website will be updated as well. That spreadsheet can either be in the form of a [Google Sheet](https://www.google.com/sheets/about/) (which updates automatically) or a `.csv` file (which must be manually updated on GitHub). 

### How does the website get online?

Databuoy uses [GitHub Pages](https://pages.github.com/) to _automatically_ provide a free, publicly-accessible website. By copying Databuoy's open-source code on GitHub ("[forking](https://help.github.com/articles/fork-a-repo/)" it) and pasting your spreadsheet's URL into the `google_sheet_url` file, you'll have a website at `https://your_github_username.github.io/databuoy` (see the configuration section below). You can even [set up](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages/) a custom domain name!

### Configuration

To get your own version online, all you need to do is copy ("[fork](https://help.github.com/articles/fork-a-repo/)") this code and do [some basic setup](https://github.com/sunlightlabs/databuoy/wiki/Setting-up-a-catalog-with-Databuoy-and-Google-Sheets). From there, you just need to fill out your spreadsheet.