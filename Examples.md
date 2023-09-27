# Interaction with Power BI service

Through the python-pbi package, you can interact with the Power BI service to download and upload reports, etc.

## Configuration

Add all the required configuration to create the Pbi object like so:

    config = {
        'DOWNLOAD_FOLDER': './downloads/',
        'UPLOAD_FOLDER': './upload/'
    }

## Download a report

You can download a report from the Power BI service like so:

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

You can upload a report to the Power BI service like so:

    from pbi.pbi import PowerBI
    from tests.config import config

    test_pbi = PowerBI(config)

    test_pbi.upload(
        test_pbi.upload_folder,
        workspace_id=<your_workspace_id>
    )

**_NB:_** Power BI service will ask you to authenticate and upload all reports contained in the given folder to the Power BI workspace. 

## Change the dataset

# Handling the report in Python

## Opening a report

## Saving a report

# Maintenance support

## Tidying page IDs

## Tidying bookmarks

# Manipulating the report layout

## Copying visuals

## Copying pages

## Copying bookmarks

## Replacing visuals by some placeholder message

## Formatting

### Hiding visuals

### Updating font

### Manipulating slicers

### Manipulating report filters

### Updating the 'keep layer order' attribute

### Disabling headers