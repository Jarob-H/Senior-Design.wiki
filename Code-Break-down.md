## Thread Class
This class is used to run one thread in the background. This thread's purpose is to run one cycle of the
wiper(up and down). By running this operation in a thread the UI is able to continue to run on the main thread and
change the status if needed.

###init():
The class init takes in two parameters which are the stepper object that will be used along with the current microsteps being used.

### run():
The run function is the main function of the thread that is executed when the thread is started. It runs in a loop
that looks for a flag to see if the thread has been stopped. It uses the stepper object that is passed in as a parameter 
into the thread class. 

### Terminate():
The terminate function is the main function that the main thread can call to stop myThread. By calling this function the running flag is set to false which allows the while loop in the run function to break. This function is needed because the main thread is not able to access memory in the new thread so having a function to set a flag allows the user to end the thread.

## Motor Class
The motor class is what gives the UI functionality. This class communicates with the Arduino and which in turn tells the motor what to do

### home Function:
First this function sets the speed to 100 RPM. This ensure the motor is moving at a slow pace that will safely trip the homing sensor. The code then uses the Arduino object API calls to monitor the pin that the limit switch is connected to. When the sensor is tripped the while loop will break. While the loop is running the motor moves 50 steps at a time. This again ensure that small steps will trigger the sensor as soon as it is tapped.

### stop Function:
Before doing anything this function checks to see if the thread running by calling the thread function is_alive. If the is_alive function returns true then the thread is running and the stop function calls the the threads function terminate to end the thread. The stop function then homes using the home function.

### increase/decrease_speed functions:
These two functions work in similar ways. They first check to ensure they are not above or below the motor's threshold. This function then invokes the stop function to end the current thread. The function then increments or decrements the current speed and then stores it back into the speed variable. The function then restarts the thread. 



## UI Class
The operations for the CNC window wiper will be controlled on a raspberry pi 4 and 7in touch screen that is mounted on 
the outside the CNC machine.


The UI will have the following operations:
* Turn on the wipers to one of the default speeds (Slow, medium, fast)
* Turn off the wipers
* Prompt the user for a speed and amount of time they would like to run them

### window Function:
This function is the main function for the UI it creates the main window that runs the UI. It creates and laysout the button
and defines what function to execute when pressed.

### low/Medium/high functions:
These functions are functions that are executed when the respective button is pressed. They then set the varibles 
to preset values that are defined for each function. Finally, they call the Update function

