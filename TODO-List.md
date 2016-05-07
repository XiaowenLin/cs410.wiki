# meeting 3/17/16 (due after spring break)
1. learn basics of lucene
2. share yelp dataset (done)
3. divide the search engine engineering work if needed
4. front end (aaron?)

## install lucene with eclipse
0. Install Eclipse
1. Download lucene-3.6.2-src.tgz and uncompress it to a folder lucene-3.6.2-src
2. Open Eclipse. Create a project (File -> New -> Javaproject). 
   Give a project name (e.g. practicaRI), Next, Finish
3. Import the lucene core source code: 
   - In the package explorer on the left, open practicaRI folder
   - rightclick on src, then Import then General, then File System
   - "From directory": browse to the lucene-3.6.2-src -> lucene-3.6.2 -> core -> src.
     Select the java folder for import
   - in the next form, tick on the java folder (or "select all"), then Finish.
     You should see a lot of org.apache.lucene.* packages imported. 
4. Import the lucene demo source code:
   - Same with the folder lucene-3.6.2-src -> lucene-3.6.2 -> contrib -> demo -> src
   (say whatever to an "overwrite" warning)
5. Run the IndexFile.java program: 
   - look for IndexFile.Java under org.apache.lucene.demo
   - (optional) click on it to check that it opens in the editor.
     if the syntax-checker flags the "package org.apache.lucene.demo" line, 
     you did something wrong with the import, the packages are not in the right place. 
   - right click on IndexFiles.java. Run As Java Application.
   Hopefully it will run, and the console window will show
   "Usage: bla bla". This is IndexFiles Running!
6. Go to the "Run -> Run Configurations" option in the main menu, 
   look for the IndexFiles Configuration, then the Arguments tab, and enter 
   the command line you want to give indexfiles, something like:
   -docs directorydirectory\novels -index mynovelsindex
   Now run again, and it should index. 
7. You can edit now IndexFiles.java (and/or other) files and run again

## lucene tutorial
http://www.lucenetutorial.com/lucene-in-5-minutes.html  
http://www.tutorialspoint.com/lucene/

## deep learning for NLP
http://cs224d.stanford.edu/syllabus.html  
learn DP NLP in order to have sophisticated search, such as "tasty restaurant" (Xiaowen)

## integration of java and python  
http://www.jython.org/jythonbook/en/1.0/Scripting.html  
http://stackoverflow.com/questions/32264399/jython-for-java-with-textblob  

## textblob
https://pypi.python.org/pypi/textblob  
spelling correction, wordnet, sentiment analysis

## search algorithm  
1. location indexing: use location to filter the docs. we need to build index for location for this.   
2. user enter query -> remove topwords -> synset -> for each elem in synset: retrieve top 10 docs -> merge them into one ranking  
3. sentiment ranking: use the results from step 2. apply sentiment analysis to get sentiment score for each.  
4. return result to user ranked by sentiment score. user can switch to ranking by relevance. 

## extra feature: flavor classification  
classify the restaurants by flavor? and rank these restaurants within. 

## extra feature: "good for" classification  
