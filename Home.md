# Welcome to the littleDBMS wiki!

This is an academic tutorial to help learn DBMS internals by making a DBMS of your own. We plan to cover as a part of this, the various components of a DBMS - Query parser, Storage manager, Logging, locking, optimizer and so on. Let us improvise this with everyone's contribution.


## Motivation:

As an undergrad I never liked DBMS. My dislike for it was to the extent that it prevented me from opting for any elective which started with letter 'D' for a year since. When I say, I dislike it, it doesn't mean I do not use it. It is one of the most practically useful subjects after basic programming and data structures and I have used and still use it for my academic and industry projects.

When I had to choose 'topics in database design' for my postgraduate course because there were simply not enough electives, I was disappointed to say the least. I mechanically sat in the class, wrote exams and got a pass mark. We never asked for a textbook or a reference - if it was in the note, then we will read it otherwise, drop it. Hell, I never even checked the syllabus.

Fate was not so innocent. In few years, I ended up with a teaching position where my HOD offered a list of subjects out of which Advanced DBMS was the only subject I had 'learnt' even partially, at least according to my certificates. So from someone who opted out of electives because their names started with 'D' and it reminded me of 'DBMS', I ended up teaching btech and MCA students 'Advanced Database Management Systems'. God help them all!

The semester has almost come to an end. As part of the course, I had given them a project to build a DBMS. I personally have never attempted a feat of the sort and had no idea how complex it could be. To test it out, I had made bits and pieces of a DBMS and with inspiration from student's projects, I was thinking of creating a complete miniature DBMS - littleDBMS. Just for fun! Evil sadistic teachers who have fun out of students' misery... At least I hope, they learnt more from project than my lectures.


## Getting Started

Since this is a learning activity our focus would be on developing everything from scratch, so we many not use many external libraries or so. We will assume user is proficient in some programming language. Code snippets if any would be based on C language.

It is also assumed that user is familiar with DBMS - has taken a course on DBMS - has access to any of the standard DBMS textbooks. Some of them are listed below
- Fundamentals of database systems - Elmasri and Navathe
- Database system concepts - Silberchatz, Korth, Sudarshan
- Database Management system - Raghu Ramakrishnan and Johannes Gerkhe

## Pattern of learning activity
- Read on given section from any of the standard textbooks
- Come up with a simple design to implement one commonly used technique in that section
- Implement them with a specific interface
- Plugin the new component to existing part of little DBMS
