# touch-sensored-servo-motor
from gpiozero import AngularServo, Button
from gpiozero.pins.pigpio import PiGPIOFactory
from signal import pause

SERVO_PIN = 17   
TOUCH_PIN = 4
factory = PiGPIOFactory(host='127.0.0.1')

servo = AngularServo(
    SERVO_PIN, 
    min_angle=-90, 
    max_angle=90, 
    pin_factory=factory
)
touch_sensor = Button(TOUCH_PIN) 

def move_servo_open():
    print("TOUCHED: Moving servo to 90 degrees (Open)")
    servo.angle = 90

def move_servo_closed():
    print("RELEASED: Returning servo to 0 degrees (Closed)")
    servo.angle = 0

servo.angle = 0  # Set the initial position to 0 degrees (center)
print("System ready. Servo set to 0 degrees. Waiting for touch...")

touch_sensor.when_pressed = move_servo_open
touch_sensor.when_released = move_servo_closed
try:
    pause()
except KeyboardInterrupt:
    print("\nProgram stopped by user.")

finally:
    servo.close()
    touch_sensor.close()
    print("GPIO resources cleaned up.")
   
