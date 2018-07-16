## ER Diagram of tables that implement Tutoring Strategy structure for Mathspring

The tables are showing in the ER diagram below. Open the image in a new tab to view it.  
In this document abbreviations are used to refer to objects that make up the structure of a tutoring strategy.
Tables in the database also have different names than the Django/Python objects that represent them in the MSAdmin code [[https://github.com/marshall62/msadmin/blob/master/msadmin/sa2/models.py]]

Here are the objects and abbreviations:

| Abbreviation        | Full Name                           | Django Object            |       Database Table  |
| ------------------- |:-----------------------------------:|:------------------------:| ---------------------:|
|                     | Strategy                            | Strategy                 | strategy              |
|    SC               | Strategy Component                  | StrategyComponent        | strategy_component    |
| IS | Intervention Selector | InterventionSelector | intervention_selector |
| SC Param | Strategy Component Parameter | StrategyComponentParam | sc_param |
| IS Param | Intervention Selector Parameter | InterventionSelectorParam | sc_is_param |
| Base IS Param | Base Intervention Selector Parameter | ISParamBase | is_param_base |
| SCISMap | Strategy Component/Intervention Selector Map | SCISMap | sc_is_map |
| SC Param Map | Strategy Component/Strategy Component Parameter Map | SCParamMap | sc_param_map |


[[https://github.com/marshall62/msadmin/blob/master/docs/strat2.png]]


## Conceptual definition of the a Tutoring Strategy

Tutor Strategy:  A set of objects that defines a method of interacting with a student across tutoring sessions.  It contains three components called StrategyComponents (SCs).
Each strategy component controls one of three periods of the mathspring session.  Period 1 is during login when the system asks the user a bunch of questions (e.g. your name, surveys, who is sitting next to you, etc).   There is a **login strategy component** that defines the behavior during this period of time.   Second is a **lesson strategy component** which controls the behavior of the tutor during a _lesson_ .   Currently, a lesson is when the tutor teaches a math topic.   We have other types of lessons that are no longer actively used that used to teach a common-core-state-standard.   So there is only one type of lesson to worry about which involves math topics.   But there are several ways a topic can behave which is why we have a lesson strategy component.  The third type of strategy component is a **tutor strategy component** and this defines the behavior of the tutor when the student is solving problems within a lesson.   So it's a little confusing.   The lesson strategy component controls stuff at the beginning and end of the lesson.   The tutor strategy component controls the way the software tutors within the lesson.   For example, a lesson SC controls whether the topic is introduced and/or if it shows a demonstration problem, and/or if it tells the student the topic is complete (perhaps with scores).   The tutor SC controls what goes on during problem solving such as whether the hint button flashes if the student answers incorrectly and/or it might ask the student what their emotional state is or if they'd like to try a mini-game.

Each strategy component has some parameters that control its behavior called sc-params.   An example is the tutor sc-param problemReuseIntervalSessions that controls how many sessions before a problem can be shown to a student a second time.  Each strategy component also has a list of intervention selectors.   These are the workhorses that actually result in visible behavior. 

An intervention selector selects an intervention (e.g. a dialog asking the user if they are bored) based on some conditions that are controlled by parameters and by the student's activity within the tutor.   The parameters are called is-params and and they govern how frequently the selector actually chooses an intervention and what intervention it shows.  Within a strategy component are possibly many intervention selectors (a _weight_ is-param controls the relative priority of the different intervention selectors).  The user can deactivate is-params and sc-params to turn them off.  The user can also change the value of the is-params and sc-params.    

The lower-level objects in the diagram are intervention selectors, their parameters, and sc-parameters.   Strategies are built that have components (sc objects) that include intervention selectors (or not), set values for their parameters, and set values for the sc params.   The tables are used to build either "generic" strategies or "actual" strategies.   Generic strategies are globally available to all classes/teachers.  If an author wishes to use one of these generic strategies he may add it to his class.   All of its structure is then copied to a new set of objects that are an "actual" strategy.  The author may then go about changing the settings of this strategy to customize it.   In the database the only way to tell the difference between objects that are part of a generic strategy vs an actual strategy is that a table has a myStrategy column.   If that value is null in a row, it means the row is part of a generic structure.  The strategy table has a classId column which if null means the strategy is generic.  

The idea behind the generic and actual strategies is that we have several generic strategies that are commonly used (e.g. a strategy that asks about emotions, a strategy that uses collaboration, a strategy that shows external activities (mini-games), etc) and people who want to use them can just add them to a class and customize them a bit (e.g. set which emotions to ask about and how frequently).   That should serve peoples purposes most of the time.  I kind of fell upon a way for authors to build new strategies.  I built a generic strategy called "generic seed".  This generic strategy has components that include ALL the possible intervention selectors, their parameters, and the strategy-component parameters.   Thus if an author wants to add a new strategy to a class and configure it herself, she can start from the generic seed strategy which will create an actual strategy in her class.  She can then customize it typically by turning on intervention selectors (by default they are all inactive), activating their parameters and changing their values, and modifying values of strategy component parameters (e.g. change the difficultyRate of the lesson component to change how fast the tutor increases problem difficulty within a topic) if necessary 

Those are the basics of the objects and how they are generally used.   The MSAdmin tool has a tutoring strategies area that has several possibilities:  manipulating strategies for a teacher/class, using the Django admin forms to manipulate strategy structures (not recommended unless you really understand the gory details of the implementation), and a couple utilities for debugging and deleting.   So most people will spend time in the 
class/teacher view of strategies where they have TWO main options for adding a strategy to a class: 1. Starting from a generic strategy. 2.  Copying a strategy from another class or teacher.    Both of these operations create an actual strategy in the given class and can be further customized.   If one wishes to add a new generic strategy for others to use, one can click the "make generic" button on an actual strategy and it will copy the structures to a generic form so that others may then use this strategy.   Generally, its good to have a small number of generic strategies because its hard to know what a strategy does by looking at its name (even though there are description fields that should be filled out with text describing the function of a strategy).  

### Lesson SC Params
It is best to set these parameters in the lesson so that authors can tell how a lesson will behave.   They will pick up the following defaults if they are not set because the tutor will malfunction if these do not have values.

* **contentFailureThreshold**:  When trying to find an easier/harder problem if it can't find one, this is considered a content failure.  The threshold is how many times this is allowed to happen in a topic before it will switch to a new topic.
* **maxTimeMs** 15*60*100 = 15 minutes  Will switch topics if this time is exceeded
* **minTimeMs** 3*60*1000 = 3 minutes   Must stay in topic at least this long
* **maxProbs** 10    Must switch topics after this many problems shown
* **minProbs** 1     Must show this many problems
* **desiredMastery** 0.95   Switch topics once student reaches this mastery level


### Tutor SC Params
 It is best to set the values of these parameters in the MSAdmin so that they can be seen.  Because the tutor will malfunction if they are not properly set, defaults are given to them in the tutor.   They are:

* **pedagogicalModelClass**:  Defaults to edu.umass.ckc.wo.tutor.pedModel.BasePedagogicalModel
* **studentModelClass**: Defaults to edu.umass.ckc.wo.tutor.studmod.BaseStudentModel
* **problemSelectorClass**: Defaults to edu.umass.ckc.wo.tutor.probSel.BaseProblemSelector
* **reviewModeProblemSelectorClass**: Defaults to edu.umass.ckc.wo.tutor.probSel.ReviewModeProblemSelector
* **challengeModeProblemSelectorClass**: Defaults to edu.umass.ckc.wo.tutor.probSel.ChallengeModeProblemSelector
* **hintSelectorClass** : Defaults to edu.umass.ckc.wo.tutor.hintSel.PercentageHintSelector
* **difficultyRate** : Defaults to 2 (this is the denominator in a fraction that says how far into a remaining section of the topic to index to get the next problem e.g. 1/2 goes half-way from the current problem to the most difficult problem in the topic, when we want a harder problem or 1/2 from the current problem to the easiest problem when we want something easier)

If the learning companion is not set on the strategy, it will not have a cartoon character that comes up to pester the user.


## MSAdmin: A common use-case: Add Strategy to a Class from a Generic Strategy

A user logs into MSAdmin and wants to add a new tutoring strategy to their class (user: David Marshall, class: alpha1).   

1. Select Tutoring Strategies | Configure a Class with Tutoring Stragies
2. Use the pulldown menu to select the teacher (David Marshall)
3. Select the alpha1 link (class 1022)
4. Select Start from generic strategy tab 
5. Select Generic Seed from the pulldown menu

You will now see a new strategy "Generic Seed Actual-1" under the list of strategies used by this class.
Click the wrench icon next to this strategy so we can edit its details.

Open up the Login Seed and go into the interventions (You will see six).  Note the checkbox next to the intervention selectors are all OFF which indicates the selector is not active in this strategy.  To make the strategy ask the user his name when he logs into Mathspring, turn on the StudentName intervention.  Also, lets say you want to give the student a pre and post test when they login.   Activate both the Pretest and Posttest interventions.  We have a simple mechanism in the tutor which says that the each component (here the login component) has a set of interventions to select from when the user triggers a certain event (here the event is logging in).   The system goes through the interventions in a certain order (dictated by their weight) asking each one if it has anything it wants the student to do.  Login proceeds through these interventions and their possible tasks until all have been checked and then the student proceeds to the tutor. 

You should now drill into the three interventions you activated within the login seed and set parameters.
First, we drill into StudentName.  It has two parameters that should be activated using the checkbox.  The _weight_ parameter is found on every intervention and controls its relative importance in the order from which the system selects interventions.  A weight of 1 means its a high-priority intervention and should be shown before others.  Getting the student name isn't that important and has a default weight of 3 which generally means that it will be third in the sequence behind other more important interventions.  But we don't have any other things we want to ask the student except the pre/post test so we'll set the weight to 1 to make it ask the student name first.  Do this by clicking on the pen icon next to the weight and a dialog will come up where the value can be set to 1 - save the dialog to exit.   Now we set the runFreq to "once" which means that we only ask the student his name on one login (the first login) and don't bother him with this question on subsequent logins.   StudentName is now active with parameters active and set to values.

We now activate the Pretest and Posttest interventions.  They have more parameters that all need to be activated and set.   The defaults for most of them are fine.   Because we want the Pretest to come after asking the student name, set the Pretest weight to 2.  The most important selection is preposttestName so click on the pen icon to get the dialog open.  We're going to select which pretest this class will get from the pulldown menu.  You'll need to know the name of the pretest (available in the Surveys section of MSAdmin) and select it.
Note that you can edit the start message that is given at the beginning of the survey.  The run frequency of the survey is oncePerSession rather than once.  This is because we have a requirement that a student complete a survey before being allowed to proceed to the tutoring.  It is possible that a student logs in, does part of a pretest survey but not all.  On subsequent logins, we want the system to check to see if there are more pretest problems for this student to complete before moving on.  Thus the runFreq of oncePerSession means the Pretest intervention is run each session.  What is meant by "run" is that the intervention is asked to see if it has anything it wants from the student.  It doesn't mean that it definitely will have something.  So the Pretest intervention will always be called on login and it will ask the student to answer questions until he completes the test.  Once that happens the Pretest intervention will still be called at login time but won't ask the student to do anything.    Set up the Posttest intervention similarly but it will use a different preposttestName and its weight should be set to 3 so it comes after the student name and pretest.

We now have a login sequence that will first ask the student his name and will then present a pretest.  Once the pretest is complete the PostTest intervention will be checked.  Typically the posttest doesnt have anything for the student to do until an administrator uses a teacher tool to turn on the post test.  When the post test is turned on the the PostTest intervention will return an activity for the student when they next login and it will behave similar to the pretest in that it will require the student to finish the post test before heading into the tutor.    

We have completed the set up of the login component.

The next component to worry about is the lesson seed.  Drill into it.   The lesson what we call the portion of time the student spends in a math topic.  Each lesson has a beginning, middle, and end.   At the beginning of a lesson (or a topic) we typically want to introduce what we are about to work on (a TopicIntroIS) and perhaps show a demonstration problem (DemoProblemIS).  At the end (when there are no more problems to solve) we may want to tell the student we are about to switch to a new topic (TopicSwitchAskIS).  Let's say we want the system to first introduce the topic, then show a demo problem, and then alert the student when they are about to move to a new topic.  This means activating all three interventions and activating/setting their parameters.  This should be fairly straightforward in this case and the default values for the intervention selector parameters are fine.

We didn't mention any interventions that take place during the middle of a topic because this falls into the final component of the strategy (tutoring).   If we drill into the tutoring seed component you'll see interventions that take place during the problem solving activities within a lesson.  Generally there are two types of user events that these interventions respond to:  NextProblemEvent (when they click the button asking for a new problem),  AttemptEvent (when they click on an answer in a multi-choice or submit a short answer).
Currently, there's nothing in the interface to indicate which type of event these interventions respond to and you just need to know that HighlightHintButton is the only intervention that responds to AttemptEvents and all the others respond to NextProblemEvents.   

We'll set up a common behavior which is to have the system flash the hint button when the user incorrectly attempts twice on a given problem and it will ask about their emotions confidence and excitement.
Activate HighlightHintButton and set the two parameters to on.  weight of 1 is fine since its the only intervention that runs when the user makes an attempt.  The threshold parameter says how many incorrect attempts must be made before the hint button is flashed.  Set it to 2.  AskEmotionIS is more complicated to set up.  Activate it and look at its parameters.  

The strategy now has all its intervention selectors activated and set up.   The only thing left to do is to set the parameters of the strategy components themselves.   The login strategy component doesn't have any parameters at this time so we only need to worry about the lesson and the tutoring.  By default the generic seed strategy doesn't turn on any sc parameters explicitly so the strategy we've built will show them all as being inactive.  However, Mathspring will function even though all the SC params are inactive; it will just use some internal defaults.  But this isn't a good way to define the strategy because you can't see what those defaults are that Mathspring is using.  So it is best to activate the SC parameters of the lesson and tutoring SCs and set the values.  All these parameters have defaults shown when you drill into them in MSAdmin and usually these values can be left alone.  The lesson SC has some parameters you might want to change the value of if you want to control the duration of topic.  The tutor SC has some parameters for controlling the difficulty rate and reuse of problems that have been shown/solved.

Once these are set you have almost completed the configuration of your strategy.  Now the best thing to do is to give it a good name, description, and set its learning companion.  Click the pencil icon next to the strategy name and you can change the name to something that describes what your strategy does.  You should put in a description that says how this strategy behaves and finally, if desired, give the strategy a learning companion (by default the strategy will not use one).   You are now done.

Notice at the bottom of this page there is a "Make strategy global" button.  If you click this, it will make a copy of this strategy that is global (generic) so that it becomes available to all authors in all classes.  Use this wisely.  It is not good to have a LOT of generic strategies because it gets difficult to look at their names and figure out what they do.  Only create global/generic strategies when you know its something that is pretty different from other global strategies and when you know you want to use it in a lot of situations.

## Operations on Generic Strategies

A very rudimentary editor exists that allows deletion of generic strategies.  One can also change their names, descriptions, and learning companion which is a good thing to do if the generic strategy was created from an actual strategy.

Use Tutoring Strategies | Generic Strategies to get to this editor

If you need to do deeper editing of a generic strategies structure, use Tutoring Strategies | Admin for Generic Strategies.   This is the Django built-in table administrator which is good for editing things.  Just make sure you are working on the correct tables and rows.  Only a developer should be using these forms.

## Getting a strategy from another teacher or class

This is a fairly common operation where you want to use an actual strategy that exists in some other class.
Here, you just need to select the teacher, class, and strategy that you want to use and it will make a copy of it into your class.   You can then configure it further.

## Strategy Caching and its affect on users

Similar to problems and pedagogies which are cached in the Mathspring static memory for efficiency of lookup, strategies behave this way in the production system.   The first time a particular strategy is referenced by a user it is loaded and saved in cache so that other users who rely on this strategy and this user's subsequent requests will all get the strategy from cache.   

In the web.xml is an init param useStrategyCaching  which can be set to false so that no caching happens.  This means that every strategy lookup on every request pulls the definition from the db.  This means that we can alter strategy definitions while users are in the system using strategies and we can see the behavior of the tutor change.  This is great for debugging elements of a strategy while using the system but probably shouldn't be used in the production system as it is slower and is dangerous if someone goes in to mess with strategies while users are in there.

Similar to pedagogies strategies are automatically assigned to each user in a class by making sure that all the strategies used by a class are distributed among the students in the class fairly evenly.   Strategy is assigned to a user on first login.  So if a class uses 3 strategies, roughly a 1/3 of the class gets each one.


## How generic intervention selectors need to be defined with the admin area within Tutoring Strategies   

1. Create the generic intervention selector object.  
2. The config for this IS must go on its SCIS map (connection to its SC)
3. IS parameters should be created as base-is-params.  Give each a value.  When an actual IS is cloned from this generic IS, these params will be copied in as isActive=false
4. To have IS parameters that come in by default as isActive=true, connect an active sc-is-param to the SCISmap that connects the IS to its SC.

Here's the behavior when MSAdmin is used to copy a generic strategy's IS into an actual strategy:
1. The config for the actual IS copied from the generic SCISmap onto the actual SCISMap.   This is necessary in case someone wants to customize this actual strategy and then create a new generic from it.

2. IS Parameters are copied from the generic to the actual this way:   First any generic sc_is_params are copied in as actual sc-is-params and the isActive status is taken from the generic sc_is_param.   Then any remaining base-is-params which weren't among the generic sc-is-params are copied to actual sc_is_params and are made inactive.  This allows us to define generic intervention selector and to set up some default parameters that are active while leaving others inactive.   By getting remaining params from base-is-params it allows the definition of the generic IS to evolve over time (perhaps adding new params) and when we edit an older actual IS, the new params will be shown as inactive because they are obtained from the base-params of the generic.   

This also allows defining a minimal generic IS where only the desired active parameters need be added as sc-is-params and all the rest will be presented in the editor as inactive with default values where, even if left inactive, will have some safe default value that allows the intervention selector to correctly run even when a necessary param isn't activated (e.g. if weight isn't activated, it is still necessary for figuring out the priority of the IS,  if inputType isn't activated some default value will be used - similarly for other params that might get accidentally unchecked as active)  

## How generic SCs get defined in the admin area of Tutoring Strategies

SC parameters are similar to IS parameters in that the generic SC can connect to some sc-params (via sc-param-map) and set values and/or isActive=True/False.   When we make an actual SC from a generic, all mapped sc-params are copied in with their isActive status.  Then we the additional generic sc-params of the appropriate type for the SC (either lesson or tutor because there are no login params) are added in as inactive.   

This allows defining generic strategies containing SCs with parameters set up correctly so that someone can copy them to actual strategies

## Remaining Work

**TODO: LC does not get copied from actual to generic when building generic.

**TODO: In dialog for generic strategy, no LCs are in the select pulldown

**TODO:  Need to verify that all params that are required for the IS to operate do have a default value (it should be gotten from the base_is_param and not just set to some initial value within the Java implementation of the intervention selector)**

**TODO: Descriptions on IS parameters are missing in many.**

**TODO: Interventions in tutoring don't say what type they are (attempt or nextProblem).  This would be nice to see in the MSAdmin so that people know when an intervention selector actually runs. **

**TODO:  Verify that having no learning companion in a strategy results in a runtime with no LC**

**TODO:  Build the following generic strategies with these properties:**

1. External Activities strategy:  Tutoring should include external activities (mini-games).
1. Pre/Post strategy:   Login should include pre and post test, Tutoring has AskEmotion
1. Meta-cognitive strategy:  Login has pre/post tests, tutoring asks emotions.  LC is a rule-based meta-cognitive
1. Collaboration Strategy: Login asks about neighbors.  Tutoring has the Collaboration IS

All of the above will have highlightHintButton, topic Intro, Demo problem, TopicSwitchAsk, StudentName






 