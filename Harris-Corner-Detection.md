# **Results of two different modes**
**This is the chess board image I used to test this algorithm. Although I am not fancy at chess :)**
![](https://github.com/Priority-At-Next-Intersection/Corner_Detection/blob/master/result/Harris/chess.png?raw=true)

**mode 1: Sort all coners by Intensity, select the best points using threshold 'param'**

![](https://github.com/Priority-At-Next-Intersection/Corner_Detection/blob/master/result/Harris/result%20mode%201.png?raw=true)

**mode 2: Choose the best one of every 'param' x 'param' local regions**

![](https://github.com/Priority-At-Next-Intersection/Corner_Detection/blob/master/result/Harris/result%20mode%202%20r%205.png)

**In mode 2, every window can only have one corner! so some corners of castle is lost. But result of mode 2 is distributed equally in the whole picture.**

**Share My Life with you**

![](https://github.com/Priority-At-Next-Intersection/Corner_Detection/blob/master/result/Harris/Building.png?raw=true)