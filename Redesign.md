This page gives an overview of the redesign of the typology project by describing the workflow and defining APIs.

## Workflow

1. Parse data sets
1. Build absolute sequences
1. Count absolute sequences
1. Build sequences that are needed for Modified Kneser-Ney smoothing
1. Calculate Modified Kneser-Ney smoothed values
1. Evaluate the resulting language models

## APIs
**General:**
* In order to allow the communication between threads, we will use [PipedOutputStreams](http://docs.oracle.com/javase/6/docs/api/java/io/PipedOutputStream.html) and [PipedInputStreams](http://docs.oracle.com/javase/6/docs/api/java/io/PipedInputStream.html). Thereby, classes will take `InputStream` and/or `OutputStream` as arguments for I/O.
* Parameters are placed in the constructors to allow `run()` without parameters
* Classes implement `Runnable`
* Classes should be run as `Thread`

### Parse data sets
_The parser API is work in progress._

**Input:**
* `InputStream` that reads input (XML) file
* Supported characters
* Optional: split punctuation marks
* Optional: add start and end tags

**Output:**
* `OutputStream` with: 
  * One sentence per line
  * Exact one white space between each word

**Constructor:**

    public XYZParser(InputStream inputStream, OutputStream outputStream, ??? allowedCharacters, boolean splitPunctuationMarks);
    public XYZParser(InputStream inputStream, OutputStream outputStream, ??? allowedCharacters, boolean splitPunctuationMarks, String startTag, String endTag);

### Build absolute sequences

Idea: Run this Class as a Thread for every type of sequence

**Input:**
* `InputStream` with: 
  * One sentence per line
  * Exact one white space between each word
* Pattern
* Index (if existent)

**Output:**
* 

### Count absolute sequences
**Input:**
**Output:**
### Build sequences that are needed for Modified Kneser-Ney smoothing
**Input:**
**Output:**
### Calculate Modified Kneser-Ney smoothed values
**Input:**
**Output:**
### Evaluate the resulting language models