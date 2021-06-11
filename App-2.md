<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro2diagram.png" width="70%"></img> 

### Content
* <a href="#brief_description">Brief Description version 1.0</a>
* <a href="#top_navigator">Top navigator</a>
* <a href="#help_button">Help button</a> 
* <a href="#start">Start button</a> 
* <a href="#inverse_button">Inverse button</a> 

<a id="brief_description">

### Brief Description version 1.0

**Input:**

event.accelerationIncludingGravity + event.acceleration

**Sound Engine:**

<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/audio2Diagram.png" width="40%"></img> 

**Visual Feedback:**

A pink dot which moves inside the “microwave oven” in sync with the tilting of the phone. The dot’s opacity is mapped to the speed of movement.

**Control:**

* Button to start handle motion events and starting the Tone.Transport
* Button to switch between inverted and non-inverted mapping mode
* Sensor control: The orientation of the phone controls the values of the effects, as well as the activation of the three different patterns. The movement speed is mapped to the tempo of the random loops.


</a>

<a id="top_navigator">

## Top Navigator

As in App 1, the top navigator menu is made to easily be able to switch between the apps. The active tab is classed as "active" and will appear in a different colour. 

``` html
 <div class="topnav">
    <a href="./index.html">App 1</a>
    <a class="active" href="./prototype2.html"> App 2</a>
    <a href="./prototype3.html">App 3</a>
    <a href="./feedback.html">Feedback?</a>
  </div>

```
See [App 1](https://github.com/FractionMari/micro/wiki/App-1/#top-navigator) for more information.


<a id="help_button">

## Help button

The help button includes the information that the user needs to understand how to use the app. The button is formed as a collapsible, that opens and closes when it is pressed. The code for the collapsible was borrowed from [w3scools.com.](https://www.w3schools.com/howto/howto_js_collapsible.asp)

``` html
<button type="button" class="collapsible" id="helpButton">?</button>

    <div class="content">
      <p>How to use this app:
          <div class="dots">
    
            <li> This app must be used on a phone/tablet</li>
            <li> Press button below to start </li>
            <li> Tilt your phone to activate/deactivate random loops</li>
            <li> Tilt your phone to control effects</li>
            <li> The speed of the loop goes down when you move your phone. </li>
            <li> Use the Inverse button to get the opposite effect. </li>
      </div>
      </p>
    </div> 
```

See [App 1](https://github.com/FractionMari/micro/wiki/App-1/#help-button) for more information.
</a>


<a id="start">

## Start button

In this version of the micro apps, instead of a synth, there is a random generator creating a three arrays of random notes that will continuously be played after this button is pressed. The random arrays are created with the function createRandomness() which will be executed when the page is loaded: ```<body onload="createRandomness()">```

Below is the code that shows how the random arrays of note are made:
``` javascript
   // Random tone generator 
  const freq = note => 2 ** (note / 12) * 440; // 440 is the frequency of A4

  const notes = [ -15, -14, -13, -12, -11, -10, -9, -8, -7,  -6, -5, -4, -3 ,-2, -1, 1, 2, 3, 4, 5, 6, 7, 8, 9]; 

  let randomArray = [];
  let randomArray2 = [];
  let randomArray3 = [];
  function createRandomness() {
    for (var i = 0; i < 100; i += 1) {

      const randomNote = () => notes[Math.random() * notes.length | 0]; 
  
      let random = freq(randomNote());
      randomArray.push(random);
  

      const randomNote2 = () => notes[Math.random() * notes.length | 0];
     let random2 = freq(randomNote2());
     randomArray2.push(random2);
  
     const randomNote3 = () => notes[Math.random() * notes.length | 0]; 
     let random3 = freq(randomNote3());
     randomArray3.push(random3);

  };
  }
```

Three individual Tone.Patterns are then made, with a synth each, each starting to play it's own randomArray.

``` javascript
var pattern = new Tone.Pattern(function(time, note){
	synth.triggerAttackRelease(note, 0.5);
}, randomArray);
var pattern2 = new Tone.Pattern(function(time, note){
	synth2.triggerAttackRelease(note, 0.5);
}, randomArray2);
var pattern3 = new Tone.Pattern(function(time, note){
	synth3.triggerAttackRelease(note, 0.5);
}, randomArray3);

pattern.start();
pattern2.start();
pattern3.start();
pattern.mute = true;
pattern2.mute = true;
pattern3.mute = true;
```

Inside the handleMotion(event) function, the patterns are turned on and off with if and else if statements, deciding thresholds for when the patterns will be muted and not. The orientation of the phone (here given as the variables yDotValues and xDotValues), are giving these thresholds:

``` javascript

        // multiplying with 6 to get values from 0-120
        let xDotValues = (((event.accelerationIncludingGravity.x * -1) + 10) * 6);
        // multiplying with 3 to get values from 0-60
        let yDotValues = ((event.accelerationIncludingGravity.y  + 10) * 3);
        
        //effects:
        phaser.baseFrequency.value = 100;
        phaser.frequency.value = xDotValues;
        phaser.octaves = (yDotValues / 10);
        pingPong.feedback.value = (xDotValues / 200);

        // On and off Pattern1
        if ((yDotValues < 30) && (xDotValues < 30))
        pattern.mute = false;

        else if ((yDotValues > 40) && (xDotValues > 80))
        pattern.mute = true;

        // On and off Pattern2
        if ((yDotValues < 30) && (xDotValues > 80))
        pattern2.mute = false;

        else if ((yDotValues > 40) && (xDotValues < 30))
        pattern2.mute = true;

    
        // On and off Pattern3
        if (yDotValues < 3)
        pattern3.mute = false;

        else if (yDotValues > 45)
        pattern3.mute = true;
```


When the button is pressed, the Tone.Transport is activated:

``` javascript
    document.getElementById("looper1").addEventListener("click", function() {

      Tone.start();
      window.addEventListener("devicemotion", handleMotion);

  // Request permission for iOS 13+ devices
  if (
    DeviceMotionEvent &&
    typeof DeviceMotionEvent.requestPermission === "function"
  ) {
    DeviceMotionEvent.requestPermission();
  }
      Tone.Transport.start();

  });```
</a> 


<a id="inverse_button">

## Inverse button

The inverse button gives the variable _inverse_ a boolean value of false or true. By default, inverse is set to _true_, and the Inverse button is _on_. In this version of the micro apps, the BPM (beats per minute) of the Tone pattern sequence is mapped to the speed of movement. When the inverse variable is set to true, BPM will decrease according to the amount of movement which is forced upon the phone. 

``` javascript

    // Switch between inverted and non-inverted volume-control, 
    // and visual feedback indicated by the opacity of the element in GUI
    if (inverse == false)
    //gainNode.gain.rampTo(newAcc2, 0.1),
    Tone.Transport.bpm.rampTo(tempo2, 0.5),
    elem.style.opacity = newAcc2;
    else
    // more smooth change of volume:
    //gainNode.gain.rampTo(newAcc, 0.1),
    Tone.Transport.bpm.rampTo(tempo, 0.5),
    elem.style.opacity = newAcc;
```
</a> 
