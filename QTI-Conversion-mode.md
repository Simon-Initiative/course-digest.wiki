## QTI®
QTI® ([Question and Test Interoperability](https://www.1edtech.org/standards/qti)) is a well recognized specification for machine graded assessment items. Most LMSs implement some mechanism for QTI import/export, though not always to the most current specification, and many test banks are available in QTI format. The course-digest tool can be used to convert QTI-format exports of quiz questions into a Torus-ingestible archive.

## Usage
See the Wiki [Home Page](https://github.com/Simon-Initiative/course-digest/wiki) for instructions on setting up and running the course-digest tool.

The QTI conversion mode is invoked by operation argument <code>qti</code> and otherwise takes same parameters as the convert operation. Short form:

<pre><code>npm start -- qti -i inputDir</code></pre>

_inputDir_ should be path to a folder containing one or more QTI packages in .zip format (must have this extension). Note spaces are required on both sides of the double-hyphen which serves as a separator.

This will add all convertible questions into an ingestible archive as activity bank items. The intention is that these questions may then be made available for use in existing torus courses via the Torus Content Remix facility.

## Question types handled
* Multiple Choice, 
* Check All That Apply, 
* Dropdown items (maybe multiple), 
* Short Answer numeric, and 
* Short Answer numeric with dynamic variables (corresponding to Canvas "Formula" question types).  

Questions are tagged with the title of the assessment they came from, as specified in the export.

## Limits
* This version handles only QTI version 1.2 format, ideally as exported by Canvas. It has also been run successfully on exports from Blackboard which use the same basic QTI version. It detects newer QTI 2.x format files and fails with a message.
* All items receive Torus default scoring: one point per question with no custom partial credit.
* Questions with images or other media were not in our sample set; these are not yet handled, though expected in future versions.
* Any custom feedback is not processed.
* The conversion of calculated questions may be fragile since the answer formula is arbitrary mathML and issues can arise about required precision in answers. Code generated for calculated questions should be carefully reviewed. 

