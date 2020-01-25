Welcome to the Robot-Fruit_Game wiki!

Wiki
The project contains a few classes the robots class ,fruits class, route class (graph), gameAlgorithms class and the GUI of the game – there are 2 GUI , one for the manual game and the second for the automatic game:
robots class: this class represent the robots of the game with an ID, source – current location of the robot, destination- the location of the destination of the robot , value- how many points he robot get up to now , speed , location - the coordinates of the location ( point 3D) and  next. The class has also few constructors and the following functions:
 toString(): who return a string with the information of the robot
howManyRobot (String s): the method get the string of a level and count how many robot we need to build that level.
initFromList(List<String> str):  this method get a list of all the robots in string and add them to a Robot list . she use the function initLine to build every robot.
initLine (string lineJson): this method get a string with all the information of the robot (id , source , destination , value …) and use a constructor to build him . she return that robots.
fruits class: this class represent the fruits of the game with a type- an banana or apple, value- how many points she bring if we took him and location- where is it on the game. This class has also few constructors and the following functions:
initFromList(List<String> ls):  this method get a list of all the fruits in string and add them to a fruits list . she use the function initLine to build every fruit.
initLine (string line): this method get a string with all the information of the fruit (value, location and the type) and use a constructor to build him . she return that fruit she build.
gameAlgorithms class: that class have few contractors getters , setters and the following algorithms about the game:
clearRobotList(): that method return a new list of robots.
buildFruitList (game_service game): that method get a new game and extract from there the information of the fruit build it and add that fruit to the list of fruits. She do that to al the fruits in the game. 
initFruit (game_service game): that method get a new game and extract from there the information of the fruit build it and add that fruit to the list of fruits. She do that to al the fruits in the game. And return the list.
initRobot (game_service game): that method get a new game and put all the robot in a list and  build each robot , add him to the list of robots. And return that list.
howManyRobot (String s): the method get the string of a level and count how many robot we need to build that level.
 buildRobotList (game_service game , DGraph dg): that method get a graph and  game count how many we have in  that game with the function howManyRobot and build each robot add them to the list and send to the function startLocationRobot to know where to put each robot.
nextNode (DGraph g , int src): this method get a graph and source  and choose randomly where the robot will go.
 theNodeRobot (Robot robot): that method get a robot and return in which node that robot is close to (or above him) if is not close to any node the method return null.
 robotYouCloseTo( List<robots> l , Point3D click): this method check to which robot my click point is closest . the method return null if there is no robot who close to.
nodeYouCloseTo(DGraph g , Point3D clickpoint): ): this method check to which node my click point is closest . the method return null if there is no node who close to.
startLocationRobot(DGraph g): this method update the start location that the robot should be (she also update the source and the destination of the robot). If she doesn't found a fruit that the robot should be next to him she put the robot randomly.
theNodeOfTheRobot (Robot r , DGraph g): ): that method get a robot and Dgraph. return in which node that robot is close to such as epsilon (or above him) if is not close to any node the method return null.
TheEdgeOfTheFruit (Fruit f , DGraph g): this method return the edge that the fruit on him such as epsilon.
getGradeGame(): this method extract the grade from the information on the game from the server.
bestNextNode(DGraph g, Robot r): this mehod return to the robot where he need to go, he check which fruit is the closest and go to that fuit, with the shortest path to the source of the fruit.
MyGameGUI: this class represent the GUI of the  automatic game, he also do the game running , she have a few functions:
Empty constructor that start the game to manual game follow the level that the user chose 
initRobotFromList(List <String> l):  that method get a list who describe robot ,build each robot and put him on a list , the method return that list.
initLine (string lineJson): this method get a string with all the information of the robot (id , source , destination , value …) and use a constructor to build him . she return that robots.
Clicks(): check if the first click is on  robot and after if the second click is on a node is yes the method move the robot to the node destination we want and if not she print a message to chose again.
moveRobotByClick(): this method move the robot to him destination in the manual game.
Run(): this method is powered by the thread and while the game is running she update the location of the fruit and robot. At the and of the game she print a message of the grade.
AutoMyGameGui class : this class represent the GUI of the  automatic game, she have a few functions:
Empty constructor that start the game to automatic game follow the level that the user chose 
moveRobotAuto(): this method move the robot atomically , she chose the node she will go with the function nextNode who return the next node to go to.
initRobotFromList(List <String> l):  that method get a list who describe robot ,build each robot and put him on a list , the method return that list.
initLine (string lineJson): this method get a string with all the information of the robot (id , source , destination , value …) and use a constructor to build him . she return that robots.
Run(): this method is powered by the thread and while the game is running she update the location of the fruit and robot. At the and of the game she print a message of the grade.
*In the GUI package we have a class that responsible to paint the game (fruit, robot , graph)she also have a repaint.
If you want to play you need to run the myGamGui class it will open a windows who ask which level you want , after you chose a new Windows who ask you which game you want (manual or automatic) after that the graph will appear and the game will start.at the end of the game a new window will appear and tell you what is your score of that level.  

