## BLIA v1.5 - Bug Localization using Integrated Analysis
* [Introduction](https://github.com/klausyoum/BLIA/wiki#introduction)
* [Analysis Flow of BLIA](https://github.com/klausyoum/BLIA/wiki#analysis-flow-of-blia)
* [Architectural Design of BLIA](https://github.com/klausyoum/BLIA/wiki#architectural-design-of-blia)
* [How to use](https://github.com/klausyoum/BLIA/wiki#how-to-use)
* [Dataset and Resultset](https://github.com/klausyoum/BLIA/wiki#dataset-and-resultset)

***

_If you are interested in BLIA and any questions, please create a issue at https://github.com/klausyoum/BLIA/issues then it will be sent to authors of BLIA._

## Introduction

Developers generally trace the location of buggy source files based on the contents of bug reports, which include the report date, scenario in which the error occurs, product version, reporter, status and other fields. When an exception occurs, the user submits a bug report with stack traces. Developers grasp the bug scenario and then find the suspicious source files, which include the main words in the bug report. Stack traces are significant for localizing buggy source files and lines. The code line can be traced by finding the method names or class names in the bug report. Comments in bug reports include additional information that was not included when submitting bug reports. They also include the stack traces or crash logs of the software program. 

In addition, similar bug reports that have been fixed also assist defect localization. If developers have found similar bug reports in a bug/issue management system, the fixed files of similar bug reports are candidates for the new bug report. Developers search commit logs as a source code change history in an SCM system to find related recent changes that may have produced new bugs. They analyze file, method or line differences between two versions to determine the bug location accurately.

To summarize, analyzable inputs to improve the accuracy for IR-based bug localization as follows:

* Bug report (reported date, scenario, stack traces, comments and etc.)
* Source files
* Similar fixed bug reports
* Source code change history (commit messages and differences among changes)

_**BLIA is a statically integrated analysis approach of IR-based bug localization by utilizing texts and stack traces in bug reports, structured information of source files, and source code change histories.**_  We developed our technique based on above analyzable factors from the process for handling bug reports and from previous approaches. It is a prototyping tool for research on locating the suspicious source code files and methods that need to be fixed in order to fix a bug.

The contributions of our research are as follows:

1. A novel IR-based bug localization approach termed Bug Localization using Integrated Analysis (BLIA).
2. The optimized range of parameters that control the influence rate of each piece of information analyzed.
3. Bug repositories for our experiments were extended. The comments, fixed methods and fixed commits for each bug report were inserted.

![Overview of BLIA](https://github.com/klausyoum/BLIA/blob/master/image/Overview-v1.5.png)

_Keywords: bug localization; information retrieval; bug report; stack traces; code change history, method analysis_

## Analysis Flow of BLIA

(a) File level's analysis flow of BLIA
![File level's analysis flow of BLIA](https://github.com/klausyoum/BLIA/blob/master/image/AnalysisFlowForFileLevel-v1.5.png)

(b) Method level's analysis flow of BLIA
![Method level's analysis of BLIA](https://github.com/klausyoum/BLIA/blob/master/image/AnalysisFlowForMethodLevel-v1.5.png)

Figure (a) and Figure (b) present the overall analysis flow of BLIA for bug localization. [BLIA v1.0](https://github.com/klausyoum/BLIA/wiki/BLIA-v1.0), which is a preliminary version, focused on bug localization at the file level (Figure (a)). Current BLIA v1.5 extends the implementation to the method level. We build our techniques based on rVSM as an IR model and the bug report analysis of BugLocator. During the first phase (Figure (a)) we extend analysis of the comments in bug reports. We add analysis of the difference between two versions to implement bug localization at the method level. We perform integrated analysis of the structured information in source files, analysis of stack traces in bug reports and analysis of commit log messages at the file level. From this phase, the files are ranked according to their integrated suspiciousness score, BliaFileScore. They are also used as input for the second phase of bug localization at the method level. We integrate similarity analysis between methods in ranked files and bug reports, and  analysis of commit log messages at the method level. Finally, the ranked suspicious methods are listed according to their integrated suspiciousness score (BliaMethodScore).

## Architectural Design of BLIA
![Architectural Design of BLIA](https://github.com/klausyoum/BLIA/blob/master/image/ArchDesign-v1.5.png)
Above architectural design shows layers of architectural design that portray the relationships among the analysis modules of BLIA. Using modules in the index layer, we parse the terms of source files, bug reports and commit log messages. We create vectors for each source file and bug reports including comments. We then save the data to DB through the data layer. The [H2 database](http://www.h2database.com/html/main.html), which is embedded, lightweight and does not require installation is used for BLIA to manage indexed data and analyze data. We send a query, which is processed from the bug report to the structured information of the source file index, to analyze the relevance score (_**StructVsmScore**_) between the bug report and each source file. We then analyze fixed bug reports similar to the new bug report. If similar bug reports have been found, the similarity score (_**SimiBugScore**_) of each fixed file is calculated. If stack traces are in the new bug report, we extract source file information from stack traces in the new bug report. We then analyze the suspicious score (_**StraceScore**_) of extracted source files. Additionally, we search commit log messages and committed changes(files and methods), which have been recently submitted, before reporting the new bug report in the SCM repository. Then we generate a calculated score (_**CommScore**_) of committed files and methods. The above analyzed four scores are integrated with three control parameters to calculate the final ranked _**BliaFileScore**_ of each source file to localize defects.

For bug localization at the method level, we calculate similarity score (_**MthVsmScore**_) between methods in the ranked suspicious files and the bug reports. The method names in top ranked files is treated as the query, and the bug reports as the target documents to calculate similarity. As we mentioned, at the time of analysis of commit log messages, _**CommScore**_ for committed methods is also calculated. By integration of two scores with a control parameter, the final ranked _**BliaMethodScore**_ of each method is analyzed.

## How to use
### Development Environment
* OS: OS X EI Captian v10.11.4
* IDE: Eclipse Mars + JDK 1.7 or above.

### Preparation
1. Install **H2** database engine - http://www.h2database.com/html/main.html
2. Create a local repository by running "git clone https://github.com/klausyoum/BLIA.git"
3. Make a dataset directory. Download [dataset link](https://www.dropbox.com/sh/bpkftnhrxicv091/AAA8A_zf_43Rl-aCqDW8QDvha?dl=0) then extract them.
4. Make a repository directory(e.g. C:\GitRepo) to create the repository of target projects by using git command.
 - AspectJ: git clone http://git.eclipse.org/gitroot/aspectj/org.aspectj.git
 - Eclipse: git clone http://git.eclipse.org/gitroot/platform/eclipse.platform.git
 - SWT: git clone http://git.eclipse.org/gitroot/platform/eclipse.platform.swt.git
 - ZXing: git clone https://github.com/zxing/zxing.git

### Execution and experiments
```
# Target product to run BLIA
# Select one target project within ASPECTJ, SWT, ZXING and ECLIPSE
TARGET_PRODUCT=ZXING

# Bug localization level, FILE or METHOD
RUN_LEVEL=METHOD

# Execution configurations
WORK_DIR=./tmp
THREAD_COUNT=30
OUTPUT_FILE=../Results/output.txt
			
# For Zxing
ZXING_PRODUCT=zxing
ZXING_SOURCE_DIR=/Users/Klaus/git/Dataset/ZXing-1.6
ZXING_ALPHA=0.4
ZXING_BETA=0.0
ZXING_GAMMA=0.5
ZXING_PAST_DAYS=120
ZXING_REPO_DIR=/Users/Klaus/git/zxing/.git
ZXING_BUG_REPO_FILE=./data/ExtendedZXingBugRepository.xml
ZXING_COMMIT_SINCE=2010-03-01
ZXING_COMMIT_UNTIL=2010-09-30
ZXING_CANDIDATE_LIMIT_RATE=0.1
```
1. Check **blp.properties** and **SHOULD modify each PROJECT_SOURCE_DIR and PROJECT_REPO_DIR of your environment.** Refer to the above sample part of blp.properties. You can change AHPAH, BETA, GAMMA, PAST_DAYS and CANDIDATE_LIMIT_RATE to run various conditional tests.
2. Execute the **main()** function of **edu.skku.selab.blp.BLP**
3. If you want to run BLIA with variable parameters conditions, you can use **verifyEvaluateBLIAxxx()** in **edu.skku.selab.blp.evaluation.EvaluatorTest**.
4. To check the result of BLIA's execution, run H2 Console. Then connect the DB.
 * Driver class: **org.h2.Driver**
 * JDBC URL
    - evaluation: **jdbc:h2:file:[Enter the path of BLIA project]\db\evaluation**
    - aspectj: **jdbc:h2:file:[Enter the path of BLIA project]\db\aspectj**
    - eclipse: **jdbc:h2:file:[Enter the path of BLIA project]\db\eclipse**
    - swt: **jdbc:h2:file:[Enter the path of BLIA project]\db\swt**
    - zxing: **jdbc:h2:file:[Enter the path of BLIA project]\db\zxing**
 * User name: **sa**
 * Password: _Nothing. Be EMTPY._
5. After connecting of evaluation DB, you can find the evaluation result of BLIA. And DB of the project includes detailed analyzed data from source files, bug repository, and commit history. You can refer to DB schema design document in **doc** directory.
```
SELECT * FROM EXP_INFO 
```

## Dataset and Resultset
### Dataset
We perform experiments on three open source projects, namely AspectJ, SWT  and ZXing. (Eclipse is additional target project to extend our approach.) The dataset is available at [Download dataset link](https://www.dropbox.com/sh/bpkftnhrxicv091/AAA8A_zf_43Rl-aCqDW8QDvha?dl=0).

| Project | Description | Period of registered bugs (Used source version) | #Bugs | #Source Files |
| --------|-------------|------------------------------|-------|---------------|
| AspectJ | Aspect-oriented extension to Java | 12/2002~07/2007 (org.aspectj-1_5_3_final) | 284 | 5188 |
| SWT | Widget toolkit for Java | 04/2002~12/2005 (swt-3.659) | 98 | 738 |
| ZXing | Barcode image processing library | 03/2010~09/2010 (Zxing-1.6) | 20 | 391 |

### Resultset
Our empirical experiments results of three open source projects are available at [Download resultset link](https://www.dropbox.com/s/zhc279u57mzfoom/Resultset_v1.5.zip?dl=0).