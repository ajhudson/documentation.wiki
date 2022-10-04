# Pair Programming Techniques

This is based on notes from a [pluralsight course](https://app.pluralsight.com/library/courses/pair-programming/table-of-contents).

## Why should we do pair programming?

Main reasons are:

- To transfer knowledge from one developer to another
- Fewer defects \(two heads are better than one\)

But it is worth bearing in mind that having two people work on the same ticket means there is less productivity, but the trade off is the transfer of knowledge or that you have two people overseeing the new code being produced and the end result is fewer defects. Also, the code can be more readable as it won't be written to one developers' style and this will save time in the future when another developer needs to maintain this part of the system.

Generally in pair programming you have:

- A driver \(who owns the keyboard\)
- A navigator

## When should we pair program?

- When the code is complex
- Volatile \(code that frequently changes, new features of the system\)
- Critical \(an area of the system where nobody is sure how it works\)
- Core libraries \(code which is used a lot throughout a system\)

## When should we avoid to pair program?

- Trivial code such as CRUD operations on a database
- Spiking code \(experimental/exploratory code to see if a technique is going to work\)
- When you are ill \(so as not to spread germs around the office\)

## When we already pair program without realising it

- Debugging together
- Naming convention discussions \(may seem trivial but important for readability\)
- Whiteboard design sessions
- PR's

## Other professions were pairing is commonplace

- Pilot on aircraft \(driver and navigator again\)
- Police
- Surgeon

---

## Pairing Techniques

### Ping Pong 

This is often done by taking turns in being driver/navigator with TDD practice with the following steps:

    1. Write a failing test
    2. Then switch places
    3. Make the test pass
    4. Repeat

Advantages:

- Collective code ownership
- Consistent switching
- TTD
- Shared decision making

Disadvantages:

- Frequent context switching
- Tiresome because of frequent switching

### Pomodoro

Devised by an Italian psychology student who hadn't revised enough for an exam and so used a tomato cooking time to study for ten minute intervals. _Pomodoro_ is italian for tomato.  Ensure other distractions such as email, slack are closed to ensure we can concentrate. Steps are as follows:

1. Create a list of tasks and choose most important one
2. Set the timer for 25 minutes
3. Work on the task in hand until the timer elapses 
4. Take a break for 5 minutes
5. Repeat steps 1\-4 for three or four times and then take a longer break of 15 minutes.

Advantages:

- Fewer distractions means higher productivity
- After a while you'll get a better sense of how long work will take and be able to make better estimations.

Disadvantages:

- Not as much sharing between driver/navigator roles
- Temptation to carry on through the 25 minute period when working on a big piece of work because it's been underestimated
- Need to try and find a task to fit into the 25 minute period and sometimes for a big piece this is not possible, so they have to grouped into multiple pomodoro session.

## Pair Programming Research

There have been various studies on the benefits and disadvantages of pair programming over the years. Below are two papers from 2000:

- [Strengthening the Casefor Pair Programming](https://collaboration.csc.ncsu.edu/laurie/Papers/ieeeSoftware.PDF)
- [The Costs and Benefits of Pair Programming](https://collaboration.csc.ncsu.edu/laurie/Papers/XPSardinia.PDF)

To summarise, the benefits of pair programming are:

- Fewer defects in the code
- Simpler code design
- Faster problem solving
- More learning between developers

Disadvantages:

- Cost efficiency
- Scheduling \(when can developers find time to pair up?\)
- Disagreements over code design

---

## Mob Programming

[Mobbing](http://codebetter.com/marcushammarberg/2013/08/06/mob-programming/) is when an entire team works on the same task together on the same computer \(probably via a screen projection\).

Advantages:

- Instant code review and feedback
- Collective code ownership / higher quality code
- Knowledge distribution, all the developers understand how the code works

Disadvantages:

- Hard to do remotely
- Some less confident developers of the group may shy away from contributing

For more reading, [Pluralsight](https://www.pluralsight.com/blog/software-development/mob-programming-101) also has an interesting article on mobbing. 

---

## Live Share \(Pair Programming Remotely\)

This is a great tool for pair programming where developers can work on the same branch on their own environments. It is available for both [Visual Code](https://code.visualstudio.com/learn/collaboration/live-share) \(for front end development and cross platform\) and [Visual Studio](https://visualstudio.microsoft.com/services/live-share/) \(windows only\). Typically developers will have a slack call open so they can talk to each other and a live share session in VS Code/Studio. 

---

## Git \(co\-authoring\)

After a pair programming session you can commit work to the repository with two authors like so:

```
$ git commit -m "Refactor usability tests.

>

>

Co-authored-by: name <name@example.com>

Co-authored-by: another-name <another-name@example.com>"
```

Note the double quote before the commit message, the two carriage returns and then `Co-authored-by` information. More detailed information on this is in the [github](https://docs.github.com/en/github/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors) documentation.
