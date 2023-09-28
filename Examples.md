# Interaction with Power BI service

Through the `python-pbi` package, you can interact with the Power BI service to download and upload reports, etc. This will require the [Power BI Powershell](https://www.c-sharpcorner.com/article/install-power-bi-powershell-in-your-windows-machine/).

## Configuration

Add all the required configuration to create the [`Pbi`](https://github.com/JChamboredon/pbi/wiki/Objects#pbi) object like so:

    config = {
        'DOWNLOAD_FOLDER': './downloads/',
        'UPLOAD_FOLDER': './upload/'
    }

## Download a report

You can download a report from the Power BI service (providing you have installed the [Power BI Powershell](https://www.c-sharpcorner.com/article/install-power-bi-powershell-in-your-windows-machine/)) like so:

    from pbi.pbi import PowerBI
    from tests.config import config

    test_pbi = PowerBI(config)

    report = test_pbi.download(
        'test_report',
        test_pbi.download_folder,
        workspace_id=<your_powerbi_workspace_id>
    )

_**NB:**_ Power BI service will ask you to authenticate and download all reports containing the string `'test_report'`. 

## Upload a report

You can upload a report to the Power BI service (providing you have installed the [Power BI Powershell](https://www.c-sharpcorner.com/article/install-power-bi-powershell-in-your-windows-machine/)) like so:

    from pbi.pbi import PowerBI
    from tests.config import config

    test_pbi = PowerBI(config)

    test_pbi.upload(
        test_pbi.upload_folder,
        workspace_id=<your_workspace_id>
    )

**_NB:_** Power BI service will ask you to authenticate and upload all reports contained in the given folder to the Power BI workspace. 

# Handling the report in Python

The `python-pbi` package enables to create Python [`PbiReport`](https://github.com/JChamboredon/pbi/wiki/Objects#report) objects to manipulate them.

## Opening a report

Assume you have a Power BI report named `test_report.pbix` in the folder `test_folder`. You can bring this file to memory as a Python [`PbiReport`](https://github.com/JChamboredon/pbi/wiki/Objects#report) object using the commands below:

    from pbi.report import PbiReport

    report = PbiReport(
        'test_folder',
        'test_report'
    )

**_NB:_** At this stage, the Power BI report is accessible in memory. Please check the [`PbiReport`](https://github.com/JChamboredon/pbi/wiki/Objects#report) section for a more detailed description.

## Saving a report

Assume you have a `PbiReport` object in memory named `report`. After [manipulating](https://github.com/JChamboredon/pbi/wiki/Examples#manipulating-the-report-layout) it, you can easily save it via the command below:

    report.save()

**_NB:_** The `save` method also allows to [change the dataset connection](https://github.com/JChamboredon/pbi/wiki/Examples#change-the-dataset) if needed.

## Copying a report

You can easily copy a Power BI report to a new location by using the `copy` method. Note you will have to [save](https://github.com/JChamboredon/pbi/wiki/Examples#saving-a-report) the report to actually create the Power BI file in the desired location.

    from pbi.report import PbiReport

    report = PbiReport(
        'test_folder',
        'test_report'
    )
    new_report = report.copy(
        new_name='updated_test_report',
        new_folder='updated_report_name'
    )
    new_report.save()

## Change the dataset

You can save a PowerBI report with a different dataset connection. This enables automatic deployment from a development environment to the production environment for example. See an example below:

    from pbi.pbi import PowerBI
    from pbi.report import PbiReport
    from tests.config import config

    test_pbi = PowerBI(config)

    # Download the report from the development workspace into an arbitrary folder
    test_pbi.download(
        'test_report',
        test_pbi.download_folder,
        workspace_id=<development_workspace_id>
    )

    # Brings the report to memory with python-pbi
    dev_report = PbiReport(
        'temp_folder',
        'test_report'
    )

    # Copies the report to the upload location with the production name
    prod_report = dev_report.copy(
        new_name='report',
        new_folder=test_pbi.upload_folder
    )

    # Changes the dataset from development to production dataset
    prod_report.save(
        dataset_id_from=<development_dataset_id>,
        dataset_id_to=<production_dataset_id>,
    )

    # Uploads the contents of the folder to the production workspace
    test_pbi.upload(
        test_pbi.upload_folder,
        workspace_id=<production_workspace_id>
    )

**_NB:_** For downloading and uploading, the script above assumes you have installed the [Power BI Powershell](https://www.c-sharpcorner.com/article/install-power-bi-powershell-in-your-windows-machine/).

# Maintenance support

Some Power BI implementation might make the report structure more complex than needed. Here are a couple of ways to simplify the reports automatically. 

## Tidying page IDs

As shown in the [layout](https://github.com/JChamboredon/pbi/wiki/Objects#layout) object, the pages of a report are stored as a list, along with some numbering (ordinal). You can reset the numbering using the following method:

    report._update_section_id()

## Tidying bookmarks

Bookmarks can also become a mess to maintain. Imagine you originally create quite a few bookmarks but eventually, as your report evolves, delete the associated visuals. It is not likely that you will remember which bookmarks used which visual, and eventually empty bookmarks will remain. The method below helps tidying empty bookmarks (using no visuals at all):

    report.tidy_bookmarks()

## Selecting pages

Assume your report has several pages, named 'Page 1', 'Page 2', 'Page 3', etc. You can easily remove pages from such a report, or select only some of the pages, by using the method below.

    report.select_pages(
        [
            'Page 1',
            'Page 3'
        ]
    )

**_NB:_** Selecting pages will [tidy bookmarks](https://github.com/JChamboredon/pbi/wiki/Examples#tidying-bookmarks) by default.

## Merging pages from different reports

Have you ever tried copying complex pages from one Power BI report to another? It is very tiresome, if at all possible, and still requires extensive effort to reproduce bookmarks, etc. **Not anymore!** With `python-pbi`, copying pages to another report also brings the bookmarks along, thanks to the `merge` method. See an example below, where we copy the last page of `report0.pbix` to `report.pbix`.

    from pbi.report import PbiReport

    # Creating objects
    report0 = PbiReport(
        'temp_folder',
        'report0'
    )
    report = PbiReport(
        'temp_folder',
        'report'
    )

    # Filtering the interesting page(s)
    report0 = report0.select_pages(['Last Page'])

    # Merging both reports (includes bringing bookmarks!)
    report.merge(report0)

**_NB:_** In the example above the file `report0.pbix` was not updated, as we did not apply the `save` method to `report0`.

# Manipulating the report layout

## Copying visuals

## Copying pages

## Replacing visuals by some placeholder message

## Formatting

### Hiding visuals

### Updating font

### Manipulating slicers

### Manipulating report filters

### Updating the 'keep layer order' attribute

### Disabling headers