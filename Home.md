Auto Modes

// we still have to write a command for delivery to switch

// this link contains instructions for how to write different

// modes based on which side we score on

// http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/826278-2018-game-data-details

// we start on the right side and have a straight shot

1: if (score on right side)

      driveWithUltrasonic

      EjectorUp

      switchDelivery

   else

      driveToInch(110)


// we start on the left side and have to make a right

// turn to account for exchange zone

2: if (score on left side)

      driveToInch(138)

      turnToAngle(90)

      EjectorUp

      switchDelivery

   else

      drivetoInch(110)


// we start in middle and go for either side, I'm not

// sure which one is 35 and which is -35

// for this one we need to write another turnToAngle

// that doesn't reset sensors so that we can turn back

// to 0 degrees

3: if (score on right side)

      turnToAngle(35)

      driveToInch(134)

      turnToAngle(0)

      EjectorUp

      switchDelivery

   else

      turnToAngle(-35)

      driveToInch(134)

      turnToAngle(0)

      EjectorUp

      switchDelivery
