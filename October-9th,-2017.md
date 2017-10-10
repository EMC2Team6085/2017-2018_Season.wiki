Here's an Update on everything we've been doing so far on GitHub! I've decided to just make an update now because I forgot when we did all this stuff. Soon we plan to add to the wiki once we finish everything for the day instead of just an update every once in a while. In case you were wondering we have practices every Monday, Thursday, and we want to start having practices on Saturday, but not many people are available then. We usually meet from 6:00-9:00 P.M. as well. So, it's about time we get onto the list of stuff we did so far. (Note: not in any specific order)

* Created the Resources branch
* Added a bunch of old programs and useful programs to resources
* Created ChassisTeleOpV2, which is meant to work with our Mecanum wheels, but it wasn't working. It was supposed to work by taking 3 values, speed, turn, and strafe. For each of the wheels it would use a different equation. The front left wheel used speed + turn - strafe, The back left wheel used speed + turn + strafe, The front right wheel used speed - turn - strafe, and finally, the back right wheel used speed - turn + strafe. This equation should've made the wheels work, but once again, a fail.
* Edited ChassisTeleOpV2 because we realized that our motors were using -1 as backwards, but the program was using 0 as backwards. I experimented and eventually added this:
if ((Speed==Turn)==(Strafe==0)){
        }
        else {
            if (Speed + Turn - Strafe == 0){
                FrontLeft.setPower (-1);
            }
            if (Speed + Turn + Strafe == 0) {
                RearLeft.setPower(-1);
            }
            if (Speed - Turn + Strafe == 0) {
                FrontRight.setPower(-1);
            }
            if (Speed - Turn - Strafe == 0) {
                RearRight.setPower(-1);
            }
        }
This programming section makes it so if the robot is stopped, it won't move, but if it's supposed to go backwards it will.
* Edited ChassisTeleOpV2 once again so it would strafe correctly. I switched some subtraction and addition signs and if you want to see the details just look at the commits. Before it would have the front left wheel go backward, the front right wheel go backward, the back left wheel go forward, and the back right wheel go forward. That isn't what we want and it's already pretty darn confusing so if you're curious here is a [link](https://github.com/FTC7393/EVLib/wiki/Mecanum-Wheels) that explains the Mechanum wheels's strafing abilities a bit.
* _IT STILL DOESN'T WORK_
* My fellow team member has been working on their program, but we decided to use mine instead because it was working better.
Well that's about it. The next update will be on Thursday, the 12th... probably
     -_Xander_