## Starting PyHammer

On the command line, navigate to the PyHammer folder and run with the command `python pyhammer.py`. In the ipython environment, the command `run pyhammer.py` can be used. This code should not be imported!

Along with the run command, various flags and command line options can be provided. The first time you run the code, you can supply the flag `-h` to see all options and flags available to the run command. By default, PyHammer will run in GUI mode, but command line mode can be used with the `-c` flag. A list of all options is shown below

    Options             Description
    -c, --cmd           Flag to choose to run on the command line.
    -e, --eyecheck      Flag indicating pyhammer should skip classifying
                        and go straight to checking the spectra by eye.
    -f, --full          Flag indicating the full path to the spectra is
                        provided in the input file list.
    -g, --gui           Flag to choose to run using the gui.
    -i, --infile        The full path to the input file or the name, if it
                        is in the pyhammer folder. If nothing is
                        provided, it will be asked for later.
    -o, --outfile       The full path to the output file or a filename
                        which outputs to the pyhammer folder. If nothing is
                        provided, the default pyhammerResults.csv will be
                        created in the pyhammer folder.
    -p, --path          The full path to the spectra. This is only necessary
                        if the input file list does not prepend the path to
                        the spectra filenames.
    -r, --rejectfile    The full path to the file where reject spectra will
                        be listed or a filename which outputs to the
                        pyhammer folder . If nothing is provided, the
                        default rejectSpectra.csv will be created in the
                        pyhammer folder.
    -s, --sncut         The S/N necessary before a spectra will be classified.
                        A signal to noise of ~3-5 per pixel is recommended.
    -l, --lineFile      Flag indicating if the spectral line output file
                        should be produced. Can only be produced if the user
                        does NOT skip to the eyecheck.

### Test Case

In the [test_case](../blob/master/test_case) directory is an example input file and a set of 10 corresponding spectra. Run this test case from the command line with the following command.

    python pyhammer.py -f -l -i test_case/exampleInputFile.txt

From the ipython environment use the following command.

    run pyhammer.py -f -l -i test_case/exampleInputFile.txt

You can use this test case to ensure you can properly run PyHammer.

## PyHammer Settings GUI

Shown below is the first GUI the user encounters when running PyHammer in GUI mode. If you're unsure about what information to enter or how to enter it, there are small help buttons to the right of each section describing exactly what is meant to be included in each section.

![PyHammer Settings GUI](https://i.stack.imgur.com/8L2uq.png)

The general settings that need to be provided to run PyHammer are the following.

- **Input File** - Either a file needs to be specified and provided or else created during execution. If a file is created during execution, it will general a file with a random filename that will be deleted at the close of the program. If, for whatever reason, the program does not close gracefully, this temporary input file will linger. It is safe to delete this file yourself.
- **Output File** - This will be the file to output all the results of PyHammer to. It is possible to use a file which already exists. If this is done and the user chooses to auto-classify, the results of this file will be overwritten by the auto-classification results. However, if the user skips directly to the eyecheck, the eyecheck will look at the file and determine if results already exist, allowing the user to pick up where they left off.
- **Reject File** - This file is only necessary for the auto-classification part of PyHammer. If, for any reason, a particular spectrum is not able to be classified, it will be output to this file along with the reason for the inability to classify it.
- **Spectra Path** - The Yes/No radio option allows for indicating whether or not the input file contains the full path to the spectra files (rather than just the filenames). If it does not, the user has the option of specifying a path here to prepend to the all the files in the input file.
- **Skip to Eyecheck** - Eyecheck is the process of comparing the spectra to templates yourself, "by eye". The user has the option to forgo using the auto-classification portion of PyHammer if it has already been run (and an output file already exists) and instead can jump right to the eyecheck.
- **S/N Cutoff** - If the user will be using the auto-classify part, an additional option is to specify the signal to noise cutoff. Any spectra with a calculated signal to noise below this threshold will be considered a "reject" spectra and will not be classified. Use this to remove bad spectra from your processing pipeline.
- **Spectral Lines** - The Yes/No radio option allows for the user to chooses to have the measured spectral lines be output to a `.csv` file for further processing, if they run the classification algorithm.

## Eyecheck GUI

Once auto-classification is complete, the Eyecheck GUI is displayed to the user, as shown below.

![Eyecheck GUI](https://i.stack.imgur.com/CnS0w.png)

The main component of this window is a plot showing the current user's spectrum (red) and the auto-matched spectrum (black). To the left are the controls which allow for changing the conditions on the plot. Use these controls to change the template to a different stellar classification or metallicity, or to cycle through your spectra. When moving from one spectra to another, the currently selected template will be used as the user's "matched" template for that spectra. If no spectra matches the user can choose to either mark it as "Bad" or else indicate that the spectra is a different type of star/object (e.g., it is a galaxy, white dwarf, carbon star, etc.). One important feature displayed on the right is the *Template Match Metric*. This is a metric of how well the current template spectra matches the displayed user spectrum. Effectively, it calculates the Euclidean norm between the two spectra. A lower value indicates a better match. Use this as a guide when matching spectra, but don't trust it to be perfect.

The GUI has numerous other features such as the ability to jump to any spectra in your list, remove the stitching spike at ~5580 Angstroms in SDSS spectra, smooth noisy spectra (this convolves the spectra with a 100 Angstrom boxcar filter), lock the smooth spectra state between spectra, or remove the template RMS errors from the plot.

#### Eyecheck GUI Keyboard Controls

|Key                         |Action                                               |
|:--------------------------:|:----------------------------------------------------|
|<kbd>Left</kbd>             |Earlier spectral type button                         |
|<kbd>Right</kbd>            |Later spectral type button                           |
|<kbd>Up</kbd>               |Higher metallicity button                            |
|<kbd>Down</kbd>             |Lower metallicity button                             |
|<kbd>Enter</kbd>            |Accept spectral classification                       |
|<kbd>ctrl</kbd>-<kbd>K</kbd>|Move to previous spectrum                            |
|<kbd>ctrl</kbd>-<kbd>O</kbd>|Classify spectrum as odd                             |
|<kbd>ctrl</kbd>-<kbd>B</kbd>|Classify spectrum as bad                             |
|<kbd>ctrl</kbd>-<kbd>E</kbd>|Toggle the template error                            |
|<kbd>ctrl</kbd>-<kbd>S</kbd>|Smooth/Unsmooth the spectrum                         |
|<kbd>ctrl</kbd>-<kbd>L</kbd>|Lock the smooth state between spectra                |
|<kbd>ctrl</kbd>-<kbd>R</kbd>|Toggle removing the stiching spike in SDSS spectra   |
|<kbd>ctrl</kbd>-<kbd>Q</kbd>|Quit PyHammer                                        |
|<kbd>ctrl</kbd>-<kbd>P</kbd>|                                                     |