# The impetuous

I did an online machine learning course, [CS50's Introduction to Artificial Intelligence with Python](https://online-learning.harvard.edu/course/cs50s-introduction-artificial-intelligence-python?delta=0) from Harvard and Edx, over the summer. I really enjoyed the course, it covered a fairly wide range of topics, it was well structured, and I never felt lost. The quizzes and projects also did a good job of pointing out where I really had not understood properly the first time. Most importantly, this left me feeling like I might know enough to actually do something productive. Nothing crazy, but I should be able to do something that is at least functional. 

I like board games so I decided to write a program that could play Azul. It seemed straight forward enough while not being trivial. So after thinking about it on and off for a month, I dove right in.

# Learning how to fill the wall
I know that I can't teach an agent to look at the entire board, it would be too complicated for my poor little laptop to handle. So the first goal will be to teach an agent to get a high score by filling in a single player's wall.
## Purely random
If I choose actions completely at random, I tend to get a 0 score. This is because there are always a lot of available actions that will put tiles directly in the penalty track. It is rare for a human player to do this, but not a random agent
## Partially random
This agent is random except where the penalty track is concerned.
If there are any available actions that do not involve sending tiles directly to the penalty track, this agent removes all the actions that send tiles directly to the penalty track
## Q search
The first model I tried uses a dictionary of state, action pairs to store a Q value. I chose this because I thought it would be easy to adapt one of my assignments. It also is not computationally expensive, so that is an advantage
### Observations
* This will never be very good. It only works if the state has already been encountered during training and given that there are more than 125 million possible states we are unlikely to encounter a known state very often. The likelihood for finding a known state decreases with each turn. So this can be helpful with the early game, but not after.
* This model improves much faster if it is trained on data that it generated, rather than random matches with the same score. I assume that this is because it builds on existing paths. 
* The model includes an epsilon parameter, which forces the model to choose a random action every so often (ex 10% of the time). But given the vastness of the space and the poor performance I have so far, I have disabled it for the moment