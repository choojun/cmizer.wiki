## System Configuration of Cmizer
Cmizer is developed using the Java programming language. The developed application can be executed on multiple operating systems without the need to re-compile the source codes. We have tested Cmizer with a personal computer with 2Gb RAM and 50Mb hard drive space in three types of operating systems, as follows. 
* Ubuntu 11.04, 12.04 [4] 
* Fedora 19 [31] 
* Microsoft Windows XP, 7 

## Open Source of Cmizer
Cmizer uses at least eight open source technologies for its development, as follows. 
* Apache Log4J [1] 
* Apache Commons Math [14] 
* Jahmm [16] 
* Jsci [23] 
* jMetal [26] 
* OpenCSV [15] 
* LTSpice [21] 
* NGSpice [12] 
* Java Swing [27] 

Cmizer is devised based on the Java Swing development framework. It uses Apache Log4J as part of the GUI, especially for debugging and audit trail logging. Besides that, Apache Commons Math, Jahmm, and Jsci are the core framework used for the development of the MOEA techniques. Five MOEA techniques from jMetal, an open source MOEA library, are adopted in Cmizer. Both LTSpice and NGSpice are the open source circuit simulators which Cmizer uses for circuit design optimization. OpenCSV is used as the median of interoperability within between MOEA and circuit simulators via the specification of the Comma-Separated Values (CSV) file format.  Cmizer utilizes open source middlewares; thus involving no cost of software licensing. Cmizer is a sustainable platform for solving real-world circuit design optimization problems, and it allows users to adopt built-in MOEA techniques for multi- objective optimization of circuit parameters efficiently and effectively. 