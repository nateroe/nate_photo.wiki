A web app that implements a photography website to showcase a single photographer's work.

This project is in development and has not been released.

# Overview
There are many possible features ([see Requirements](https://github.com/nateroe/nate_photo/wiki/Requirements)). Here I will describe the features that are currently implemented.

## Photo Import
On the server while Java EE is running, a daemon thread periodically inspects a local directory for new files. Currently the directory is hard-coded to `/var/photo/handoff` ("the hand-off directory"). When new JPEG files are found, they are imported.

Importing JPEG files consists of reading the relevant EXIF tags, producing several smaller scaled versions of the original, adding data to the database and moving the image files into `/var/photo/www`.

EXIF tags are read by delegating to exiftool on the command line and parsing the results.

Optionally, one can import an *expedition*. An expedition is any directory containing JPEG files found in the hand-off directory. The directory may optionally include a file named `expedition.json`. `Expedition` is a simple class, and this JSON file most usefully contains the name and description of the expedition:

`{
    "name": "Olympic National Park",
    "description": "This trip was a few days at Second and Third Beach, south of La Push, Washington."
}`

When photos and expeditions are successfully imported, files are removed from the hand-off directory.

Re-importing a file updates the database record and does not insert a duplicate. For photographs, both the filename and the EXIF date must be the same. For expeditions, the only the path to the re-imported expedition.json file must be the same.

## User Interface


