# Walstad and Wagner (2016) Disaggregation Command Line Tool

In the Spring of 2016, Walstad and Wagner released a paper suggesting that pre-post test delta is insufficient in assessing learning outcomes.  However, performing such a disaggregation is time intensive, especially if the questions appear in a different location (or order) on the pre and post test.

WW_out is a command line tool that makes this disaggregation easy.  It uses a four CSV files to generate outcomes by question and student.  The first file specifies the mapping between the assessment questions and their location on the pre and post test.  The second file is a list of student IDs to use in the assessment.  Finally, the last two files are the scantron files as routinely received from the testing center.

## Software Builds

To make the use of this software easy, I've provided two re-built versions of the software: one for Windows and one for Mac:

1. [Windows](http://downloads.bensresearch.com/ww_out_win.zip)
2. [Mac](http://downloads.bensresearch.com/ww_out_mac.zip)

Additionally, I've provided [four example CSV files here](http://downloads.bensresearch.com/ww_data.zip). 
   