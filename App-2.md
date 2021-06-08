<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro2diagram.png" width="70%"></img> 

### More
* <a href="#top_navigator">Top navigator</a>
* <a href="#help_button">Help button</a> 
* <a href="#start">Start button</a> 
* <a href="#inverse_button">Inverse button</a> 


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



