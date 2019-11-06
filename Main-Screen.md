# Main screen

The main screen provides an overview of the CSV file processing feature in PSCleaner. Three badges (Queued, Processing, and Completed) track the progress of files as they are processed. Each of these badges can be clicked on to open the folder location where the files are physically stored. Note: the folder locations [can be configured](https://github.com/NELCSU/PSCleaner/wiki/Settings).

## Define a template

![main screen no template](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-no-files.png)

Before processing any CSV files, you will need to [define a processing template](https://github.com/NELCSU/PSCleaner/wiki/Templates). This template defines what sequence of columns to expect in each CSV file, and which columns to ignore when de-identifying text. For things to work correctly, run the same type of files through the system at a given time using the correct template.

![main screen with template](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-no-files-with-template.png)

## Start processing

Once a valid template has been selected, and some CSV files are in import folder, click **Start** to begin processing the files. 

![main screen ready import](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-ready-import.png)

![file processing](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-importing.png)

## Pause processing

Click **Stop** to halt the processing queue.

![processing stopping](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-stopping-import.png)

Depending on the size of the current file, this may take some time to finish. You can also close the software completely if you cannot wait for the file to complete.

![processing halted](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-stopped.png)

## Resume processing

To resume, click **Start**. When completed, the amended CSV files can be viewed by clicking on the Completed badge.

![processing complete](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-completed.png)

## Warnings

An information message appears if you attempt to run the software without any files in the queued folder.

![missing files message](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/v037-main-screen-no-files-warning.png)