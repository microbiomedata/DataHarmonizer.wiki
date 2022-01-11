# Welcome to the NMDC DataHarmonizer wiki!

**The following content will be broken out into separate pages as needed**

_There's only one location for the hosted NMDC DataHarmonizer interface and the sample data files right now. The interface is in active development so bugs may appear and saved data files may become completely or partly incompatible with the published interface_

## How to help test the hosted DH web interface
- Optionally start by looking at the issue tracker at https://github.com/microbiomedata/DataHarmonizer/issues
- Obtain a starting data file from https://github.com/microbiomedata/DataHarmonizer/tree/master/template/dev/exampleInput
    - for a single file, you could just click on a link, click on the raw button, right click on the content, and select something like "save page as..."
    - to get a snapshot of all files from the repo, including code, visit https://github.com/microbiomedata/DataHarmonizer, click on the green Code button, and save as a zip file. Then unzip on your local computer and browse through `template/dev/exampleInput`
    - to get all of the files and stay in sync, use a git client

- Visit https://microbiomedata.github.io/DataHarmonizer/main.html?template=dev
- Click on File->Open and load one of the data files you downloaded above 
- Experiment with exploring the interface, especially using Setting->Jump and Settings->Show...
- Enter, delete or modify any cell and click the Validate button. Empty required cells will be colored red. Cells with illegal values will be colored pink.
- Note that required columns have a yellow header and recommended columns have a magenta header
- Click on the column headers to see some hints about usage. The layout is a little compact at this point. Otherwise, there are no error messages like "over-limit pH value of 39.7" at this point
- Save your data files in either a valid or invalid state and share them with Add File->upload at https://github.com/microbiomedata/DataHarmonizer/tree/master/template/dev/exampleInput
    - please use a brief but informative file name that indicates whether the file is expected to be valid or invalid and why
- Add any concerns to the issue tracker at https://github.com/microbiomedata/DataHarmonizer/issues





