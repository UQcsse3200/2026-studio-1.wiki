# Quests
This will surmise how the quest system is implemented into the game and how to add additional quests to the game.

The quest system implemented in the game is split up into essentially 4 classes. The static `Quest` class, the `QuestDisplay` class, the `QuestGiverComponent` class and then the individual types of Quests themselves (such as `JumpQuest`).

## How it's implemented
The static `Quest` tracks all of the quests and QuestGivers in the game. It does this by giving each QuestGiverComponent a uniqueNPCID that is tracked in the arrayList `uniqueNPCID`. The static `Quest` class also tracks if the QuestGiverComponent in question already has a quest assigned to it through the arrayList of `questActiveForNPCID`.

To break it down, when a `QuestGiverComponent` is created, it will ask Quest for a NPCID number through the constructor.
```
public QuestGiverComponent(){uniqueNPCID = Quest.giveOutUniqueNPCID();}
```
This is then picked up by the static `Quest` class and they are assigned a uniqueNPCID through the current size of the `uniqueNPCID` arraylist and the index in the `questActiveForNPCID` arrayList is set to false from null. Here's what that looks like:
```
public static int giveOutUniqueNPCID(){
        int uniqueID = uniqueNPCID.size();
        uniqueNPCID.add(uniqueID);
        questActiveForNPCID.add(false);
        //Add space for a possible jump quest later on.
        jumpQuestTracker.add(uniqueID, null);
        return uniqueID;
    }
```
Worth noting that we're calling `jumpQuestTracker.add(uniqueID, null)` to make sure that we can log a JumpQuest (a type of quest) later on.
Now the `QuestGiverComponent` that called `giveOutUniqueNPCID()` in its constructor is ready to get some quests!

## Getting a quest assigned to the QuestGiverComponent object
To log (in this example we will be choosing the quest type of a `JumpQuest`) a quest, you need to call the logXQuest (where X is the type of quest you want to log to the `QuestGiverComponent` object) from the `QuestGiverComponent` object. This makes a call to the static `Quest` class where it checks if the `QuestGiverComponent` already has a quest (if they already have a quest then the function will end early and return `false`), given that the component doesn't have a quest already then the Quest class will set the XQuestTracker (where X is the type of quest you want to log) at the index of the component's uniqueNPCID to a new instance of XQuest and then set the arrayList `questActiveForNPCID` at the uniqueNPCID index to `true` since they have taken up a quest.

From here on out, we will be seeing how the quest system works through how the specific quest-type of a JumpQuest works (where the objective of this quest is to jump Y amount of times) so that we can get a greater understanding of how the quest system operates:

```
public static boolean logJumpQuest(int NPCId, int jumpsToDo){
        if(questActiveForNPCID.get(NPCId)){
            return false;
        }else {
            jumpQuestTracker.set(NPCId, new JumpQuest(globalJumps,jumpsToDo));
            questActiveForNPCID.set(NPCId, true);
            return true;
        }
    }
```
## Checking the progress of our quest
So now we've set up a quest, how do we check the progress of the quest is the main question now (given that we are using JumpQuest as an example and if you wanted to use another class then you'd change out the quest-type of `JumpQuest` with the quest-type you want):

In the `QuestGiverComponent`, the function `checkJumpQuestComplete` is called when we want to check the progress of our quest. In this case, this is how the progress of a JumpQuest is checked:
```
public int checkJumpQuestComplete(){
        if(Quest.checkJumpQuestComplete(uniqueNPCID)==-1){
            throw new  NullPointerException("A QuestGiver component tried to call checkJumpQuestComplete when " +
                    "there isn't a quest to check the progress of i.e. it returned null");
        }else{
            return Quest.checkJumpQuestComplete(uniqueNPCID);
        }
    }
```
This makes a function call to the static `Quest` class. Here's how checkJumpQuestComplete is implemented for example:
```
public static int checkJumpQuestComplete(int NPCId){
        if(jumpQuestTracker.get(NPCId)!= null) {
            return jumpQuestTracker.get(NPCId).checkQuestProgress();
        }else{
            //There is no jumpQuest to check because it wasn't set up
            return -1;
        }
    }
```
As we can see, the function makes a checkQuestProgress() call to the JumpQuest that is assigned to the `QuestGiverComponent`.

Now we've seen `Quest` make a function call to the JumpQuest object, let's see how that works in the class:
```
public class JumpQuest {
    float jumpsToDoTotal;
    float globalJumps = 1;
    public JumpQuest (int jumpsToDo, int jumpsHaveDone){
        this.jumpsToDoTotal = jumpsToDo + jumpsHaveDone;
    }
    //Gives out the quest progress in a percentage
    public int checkQuestProgress(){
        if((globalJumps/jumpsToDoTotal)*100 >100){
            //To avoid giving out over 100%
            return 100;
        }
        return (int) ((globalJumps/jumpsToDoTotal)*100);
    }
    public void checkGlobalJumps(){
        globalJumps=Quest.getGlobalJumps();
    }
}
```
As we can see, `checkQuestProgress` returns the progress of the quest here which is recursively called back now to the `QuestGiverComponent`.

## Clearing a quest
The `QuestGiverComponent` makes a function call of `clearJumpQuest()`:
```
public void clearJumpQuest(){
        Quest.clearJumpQuest(uniqueNPCID);
    }
```
Quest recieves the function call and cancels the quest:
```
public static void clearJumpQuest(int NPCId){
        jumpQuestTracker.set(NPCId,null);
        questActiveForNPCID.set(NPCId,false);
    }
```
## How statistics are tracked
The main advantage of having the static Quest class is that we can use it as a way to store a count of various actions throughout the game which we then give as parameters to the quests.

````
//Statistics tracker
    private static int globalJumps = 1;
````
````
public static void incrementGlobalJumps(){
        globalJumps++;
    }
    public static int getGlobalJumps(){
        return globalJumps;
    }
````
## How the quest box works
The component of `QuestDisplay` ...