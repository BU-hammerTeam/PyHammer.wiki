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

####Test Case

In the [test_case](../blob/master/test_case) directory is an example input file and a set of 10 corresponding spectra. Run this test case from the command line with the following command.

    python pyhammer.py -f -i test_case/exampleInputFile.txt

From the ipython environment use the following command.

    run pyhammer.py -f -i test_case/exampleInputFile.txt