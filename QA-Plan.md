_How stabilization will happen, including your QA workflows used during pre­production,
alpha and beta_




# **Control:**

The control to detect bugs or other problems may be divided into two different types of controls or tests.



1- We will use a system of "quick tests". This type of test will be done when the lead programmer gives new code that in principle  is ready to implement. The realization of this kind of test will take place as follows:
 
* The head of QA will do a test of about 10 minutes to check the code acts as it is supposed.
* two members of the group will make a short five-minute test in parallel to ensure that any critical bug escapes.
 
The objective of these tests is to find critical bugs as soon as possible in order to take the other test weekly. If a bug is critical, it is informed to the head of QA using a reprocase and later, the QA will aware to the lead programmer so he can decide how to fix it as quick as possible.
 
 
![gg](https://www.google.es/imgres?imgurl=https://upload.wikimedia.org/wikipedia/commons/c/c4/Lleyn_sheep.jpg&imgrefurl=https://en.wikipedia.org/wiki/Lleyn_sheep&h=688&w=965&tbnid=qio0hPpV6QqM8M:&docid=1iFKKW4mCUr6ZM&ei=J7HlVp_EBIGpadWXoHg&tbm=isch&ved=0ahUKEwjf84mTpb7LAhWBVBoKHdULCA8QMwgzKAIwAg)
![1st test workflow](http://imgur.com/WByeKKN)


2- There will be a system of weekly tests. This test is done every one or two weeks, depends on progress in the code section and will be as follows:
 
* The whole group will meet and meanwhile make an intensive test of about 15 minutes. This test can detect all types of errors and then the group will create a list of all the bugs that are found and classify them.
 
* One or more external people will make a test, also 15 minutes to check for bugs that the team has not found as an external person can find bugs where the team might not have looked at.
 
The objective of these tests is to find critical and major bugs, classify and send them to the lead programmer so bugs can be fixed.
 
 
 
![2nd test workflow](http://imgur.com/oqKio0W)


3- Once the head of programming affirm that we have already implemented all the code necessary to make the point of delivery, such as the presentation of the alpha, the team will be limited exclusively to playtest.
The team will meet again and play the game simultaneously for about thirty minutes. Once the time is over we will collect all the bugs have been found and will be fixed later. Once solved, the playtesting will be repeated over and over until no member of the team finds a bug.

The objective of this test is to eliminate all the bugs.
 
Subsequently one or more persons will also do external playtesting to see if they are able to find bugs that the team could not.

![3rd test workflow](http://imgur.com/eyhF6wZ)

# **Classification**

We will classify the bugs using "reprocases". Here is a small standard template of the type of reprocase we will use with a small definition of every part:


### * _Class_

We will classify the bugs in three type of classes:

1. Critical bugs: Type of bug that does not allow the player to continue playing.

2. Major bugs: These bugs are general errors that negatively affects gameplay for the user, but do not halt progression.

3. Minor bugs: These bugs are minor errors that do not significantly affect gameplay, and may be difficult for the average consumer to notice or detect.



### * _Type_

We will classify the bugs in three type according to what field of the game it affects:

1. Graphics

2. Sound

3. UI

4. Gameplay

5. IA

### * _Frequency_

This describes how often the bug appear during the playtesting

### * _STEPS TO REPRODUCE_

This describes what the player has to do so the bug appear.


### * _RESULTS_

This describes what the bugged code does instead of its original purpose.


### * _ADDITIONAL INFO_

This describes some more info about the bug. His part is optional.





# **Workflow:**





1-At this point code is being written until it accomplishes its purpose.


2-At this point code has been written and it is ready to be tested.


3-At this point code is tested to ensure that there are no bugs and that it accomplishes its function.



4-Once finished the test, two things can happen:

    a.There are no bugs or their priority according to the type of test is less important and the code passes to the done state
    b.One or more priority bugs have been found depending on the type of the test and the tester has to send a reprocase for every bug found to the QA leader.


5-If a reprocase is sent to the QA leader, he has to check the bug and then contact with the lead programmer to plan a solution.

    a.Is possible that the reprocase sent by the tester has not been sent correctly, so the head of QA can ask to the        tester he has to create a new reprocase, this time done well.


	