# Walstad and Wagner (2016) Pretest/Posttest Disaggregation Command Line Tool

In the Spring of 2016, Walstad and Wagner [released a paper](http://dx.doi.org/10.1080/00220485.2016.1146104) suggesting that the pretest/posttest delta is insufficient in assessing learning outcomes.  However, performing such a disaggregation is time intensive, especially if the questions appear in a different location (or order) on the pre and post test.

WW_out is a command line tool that makes this disaggregation easy.  It uses four CSV files to generate outcomes by question and student.  The first file specifies the mapping between the assessment questions and their locations on the pre and post test.  The second file is a list of student IDs to use in the assessment.  Finally, the last two files are the scantron files as routinely received from the testing center.

## Software Builds

To make the use of this software easy, I've provided two pre-built versions of the software: one for Windows and one for Mac:

1. [Windows](http://downloads.bensresearch.com/ww_out_win.zip)
2. [Mac](http://downloads.bensresearch.com/ww_out_mac.zip)

Additionally, I've provided [four example CSV files here](http://downloads.bensresearch.com/ww_data.zip). 

## Usage Instructions

Using the sample data files, we can walk through the process of running the command line software.  The zip file contains four data files.  Exams 1 and 2 are the scantron raw format.  For the purposes of the fake files, I've made up some students with responses.  Students.csv is simply a list of student IDs to use in the assessment process.  In many cases you might simply copy the IDs from one of the exams. However, this feature allows you to analyze a subset of the students such as majors.  Finally, assessment_questions.csv contains the question numbers for each of the questions you wish to analyze.  The first column is the assessment question ID. The column Exam1 specifies which number the question appeared on the first exam (or pre-test); Exam2 specifies where it appeared on the second exam.  This way, the question positions on each exam don't have to match.

### Scantron Format

The software assumes the two exam/scantron files have the following characteristics:

1. The first row is the answer key
2. The second column is the student ID
3. The third column of the first row specifies the number of questions
4. The fourth column and higher are the student answers

The software will compare the answer key (first row) to each students answer thereby determining if the student correctly answered the question.

### Preparing to run the Program

WW_out is a command line program that can be run from the command line of Windows or Mac OS X.  The first step to running the program is to locate both the executable file for your platform and the data files in the same directory (folder).  For instance, let's assume you've created a directory named "WW" on your desktop.  Using the extraction tool of your choice, you would copy the file "WW_out" and all assessment files to that folder.  With that, you should start you command prompt program.  In Windows you can start the command prompt by typing "CMD" into the Windows search box.  On the Mac, you can type "Terminal" into Spotlight Search.

### Running the Program

To run the program, you first must navigate to the folder containing both the program and your assessment files.  Using the example above, you can navigate using the following commands:

Windows:

`cd %HOMEPATH%`
`cd Desktop\WW`

Mac:

`cd ~`
`cd Desktop/WW`

From the terminal or command line window, type the following:

Windows:

`ww_out -a "assessment_questions.csv" -p "exam1.csv" -f "exam2.csv" -s "students.csv"`

Mac:

`./ww_out -a "assessment_questions.csv" -p "exam1.csv" -f "exam2.csv" -s "students.csv" `

I've assumed that the data files and the program are in the same directory and you have navigated to that directory in the command line window.  -a specifies the file containing the mapping between the assessment questions and the two exams.  -p specifies the CSV file containing the pre-test in the scantron format. -f indicates the file with the post-test in the scantron format.   Finally, -s indicates the file with the list of student IDs.

Running this command will result in three files:

1. Walstad_Wagner_types.csv - The disaggregated outcomes by assessment question number
2. Walstad_Wagner_types_by_student.csv - The disaggregated outcomes by student ID
3. Questions_output.csv - Outcomes by assessment question on each exam
4. Student_output.csv - Individual student performance on assessment questions on each exam