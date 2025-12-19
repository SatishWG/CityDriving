Here is the logic for the FIX ME parameters

SENSOR_DIST = 10  Frozen to 10 since it can not be anymore higher than the car speed to avoid the crash.
SENSOR_ANGLE = 15  this parameter is not used in the code. the angle values are hard coded 
SPEED = 5          Any higer speed could have made it difficult to avoid multiple crashes 
TURN_SPEED = 1    Regular turn angle (degrees/step) - has to be small to control the turns
SHARP_TURN = 30      Fixed to 30 to accomodate right angle turn in 3 steps.  Sharp turn angle for tight corners (degrees) - Too small! 5

BATCH_SIZE = 256    Number of experiences sampled per training step- # Hint: Typically 32-512 for stability. Set to half of the range 

GAMMA = 0.95        Discount factor for future rewards (0 to 1). Hint: Usually 0.9-0.99. Set to half of the range

LR = 0.005  Learning rate for neural network optimizer. Hint: Usually 0.0001 to 0.01. Set to half of the range

TAU = 0.001 Polyak averaging coefficient for soft target updates. Hint: Usually 0.001 to 0.01. Set to low value of the range

MAX_CONSECUTIVE_CRASHES = 5  Reset after this many crashes. Hint: Usually 2-10. Set to half of the range

self.epsilon = 1.0  Exploration rate - . Hint: Usually starts at 1.0 (100% exploration). Set to 1 as the epsilon is going down finally to 0.001