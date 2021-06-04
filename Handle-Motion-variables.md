We are using [handleMotion Event](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicemotion_event) from the JavaScript Sensors API to get the accelerometer data from the mobile device. The code was borrowed from The Web's Sixth Sense [JavaScript Sensor Access Demo](https://sensor-js.xyz/demo.html). Only the _devicemotion_ events are used, as showed in the code below:

```javascript
      window.addEventListener("devicemotion", handleMotion);
   
```

The code is executed when the user presses a button, in this case, the same button as activates the synth button:


<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro1.png" width="20%"></img> <img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/demo1.gif" width="20%"></img>
_The pink dot indicates that the phone is being tilted._

Inside the handleMotion(event) function, the sensor values are being executed. Anything you want to be controlled by sensor values will happen inside here.

```javascript
  function handleMotion(event) {

// things happening inside here
    }
```
As shown below, values are sourced from _acceleration_ event and _accelerationIncludingGravity_ events. 
```javascript
  function handleMotion(event) {
    let xValue = event.acceleration.x; 
    let yValue = event.acceleration.y; 
    let zValue = event.acceleration.z;

    // multiplying with 5 to get values from 0-100
    let xDotValues = (((event.accelerationIncludingGravity.x * -1) + 10) * 5);
    // multiplying with 4 to get values from 0-80
    let yDotValues = ((event.accelerationIncludingGravity.y  + 10) * 4);
    }
```
 
The amount of motion forced upon the phone is taken from the accelerometer values. If the phone is lying still, the x, y and z values will be around 0. The absolute value from x, y and z values are summed, so that any time the phone is put force upon, a positive number will be given as the value "totAcc".

```javascript
    let totAcc = (Math.abs(xValue) + Math.abs(yValue) + Math.abs(zValue));
```

The number is then scaled with the function generateScaleFunction(). The clamp() function makes sure that the value stays inside the a given range (in this case 0 and 0.9).

```javascript
    // Scaling values for inverted volume-control
    var fn = generateScaleFunction(0.3, 2, 0.9, 0);
    newAcc = fn(totAcc);
    newAcc = (clamp(0, 0.9, newAcc));
```

