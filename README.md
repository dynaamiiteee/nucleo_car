# nucleo_car
This contains the code to run on a nucleo board and what it needs to be connected to in order to function as a working car.

There will be a RWD car so there will be a front motor to control the turn of the wheels left and right and there will be another motor to control the speed
So I will need to program controls to control the turn of the wheels left and right likely using a and d keys in order to control that and will want to have those increment so it doesn't go to full turn instantly
I will also need to program a control that controls wheel spin of the rear wheels and if the motor allows it to also go in reverse probably being keys w and s also need to increment so that it builds up speed rather than going full speed instantly

To program that part I will use interrupts to be sent on key presses using the terminal
I would like to have some wireless device so that the car isn't connected to the computer by a wire so that it will be controlled more freely
Those interrupts will then write to the GPIO outputs to control the motors
There will need to be something to check if the keys are continuously pressed like a while loop inside the interrupt that increases that

Button that hits the wall

Sensor that checks if close

The LED that puts on different faces based on the proximity to contact or if contact has been made
