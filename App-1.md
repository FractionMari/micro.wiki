<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro1diagram.png" width="70%"></img> 


### Content
* <a href="#brief_description">Brief Description version 1.0</a>
* <a href="#top_navigator">Top navigator</a>
* <a href="#help_button">Help button</a> 
* <a href="#effects">Effect buttons</a> 
* <a href="#synth_onoff">Synth on/off</a> 
* <a href="#inverse_button">Inverse button</a> 
* <a href="#scale">Scale</a> 

<a id="brief_description">

### Brief Description version 1.0

**Input:**

event.accelerationIncludingGravity + event.acceleration

**Sound Engine:**

<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/audioDiagram.png" width="40%"></img> 

```javascript

const gainNode = new Tone.Gain().toDestination();
const pingPong = new Tone.PingPongDelay("4n", 0.2).connect(gainNode);
const phaser = new Tone.Phaser().connect(gainNode);
const autoWah = new Tone.AutoWah(50, 6, -30).connect(gainNode);
const synth = new Tone.FMSynth().connect(gainNode);
const synth2 = new Tone.DuoSynth().connect(gainNode);

```

**Visual Feedback:**

A pink dot which moves inside the “microwave oven” in sync with the tilting of the phone. The dot’s opacity is mapped to the gain volume of the synth.

**Control:**

* Button to start/stop the handle motion events + synth engine. Also switch to alternative synth instrument.
* Button to switch between inverted and non-inverted mapping mode
* Button to switch between 3 different scales: Diatonic, Pentatone and Whole tone
* 3 buttons to connect/disconnect synth engine with 3 different effects
* Sensor control: Pitch is on the y axis, control of effects on the y axis. Gain of synth is decided by the total amount of movement.


</a>


<a id="top_navigator">

## Top Navigator

The top navigator menu to easily be able to switch between the apps. The active tab is classed as "active" and will appear in a different colour. 

``` html
 <div class="topnav">
    <a class="active" href="./index.html">App 1</a>
    <a href="./prototype2.html"> App 2</a>
    <a href="./prototype3.html">App 3</a>
    <a href="./feedback.html">Feedback?</a>
  </div>

```

CSS:
``` css
.topnav {
overflow: hidden;
background-color: #333;
}

.topnav a {
float: center;
color: #f2f2f2;
text-align: center;
padding: 10px 3px;
text-decoration: none;
font-size: 10px;
}

.topnav a:hover {
background-color: #ddd;
color: black;
}

.topnav a.active {
background-color: rgb(197, 95, 184);
color: white;
}

```
</a>


<a id="help_button">

## Help button

The help button includes the information that the user needs to understand how to use the app. The button is formed as a collapsible, that opens and closes when it is pressed. The code for the collapsible was borrowed from [w3scools.com.](https://www.w3schools.com/howto/howto_js_collapsible.asp)

``` html
<button type="button" class="collapsible" id="helpButton">?</button>

    <div class="content">
      <p>How to use this app:
          <div class="dots">
    
        <li> This app must be used on a phone/tablet</li>
        <li> Tap the SYNTH button to start </li>
        <li> Inverted mapping makes the volume decrease when you move your phone </li>
        <li> Control pitch by moving your phone on the X axis </li> 
        <li> Activate effects from the right menu, and control them by tilting the phone</li>
      </div>
      </p>
    </div> 
```

This snippet of javascript code is included to make the collapsible work:

```html
      <script>
          var coll = document.getElementsByClassName("collapsible");
          var i;
          
          for (i = 0; i < coll.length; i++) {
            coll[i].addEventListener("click", function() {
              this.classList.toggle("active");
              var content = this.nextElementSibling;
              if (content.style.display === "block") {
                content.style.display = "none";
              } else {
                content.style.display = "block";
              }
            });
          }
          </script>
```
</a>


<a id="effects">

## Effects

The effect buttons are created so you can connect and disconnect the synth with the effects by clicking the same button. 
The three effects used are 
- ping pong delay (effectButton1)
- autoWah (effectButton2)
- phaser (effectButton3).

The effects are taken from the [Tone.js](https://tonejs.github.io/) library. Read more about the use of Tone.js in our <a href="Tone.js">Tone.js page.</a>
 
``` javascript
document.getElementById("effectButton1").addEventListener("click", function(){

  if (this.className == 'is-playing')
    
  {
    this.className = "";
    this.innerHTML = "FX1: OFF";
    synth.disconnect(pingPong);
    synth2.disconnect(pingPong);


  }else{
    this.className = "is-playing";
    this.innerHTML = "FX1: ON"
    synth.connect(pingPong);
    synth2.connect(pingPong);


}}
); 
```

</a> 


<a id="synth_onoff">

## Synth on/off button

The Synth on/off button let you switch between two different synths and turn it off. At the same time, this button activates the handlemotion event on the page. Read more about the handle motion events <a href="Handle-Motion-variables">here</a>. 

The two synths that you can select between are instruments from the [Tone.js](https://tonejs.github.io/) library: a FMSynth and a DuoSynth.

```javascript
const synth = new Tone.FMSynth().connect(gainNode);
const synth2 = new Tone.DuoSynth().connect(gainNode);
```

``` javascript
 document.getElementById("button1").addEventListener("click", function(){

    // Request permission for iOS 13+ devices
    if (
      DeviceMotionEvent &&
      typeof DeviceMotionEvent.requestPermission === "function"
    ) {
      DeviceMotionEvent.requestPermission();
    }
    
    
    if(this.className == 'is-playing'){
      this.className = "";
      this.innerHTML = "Synth: OFF"
      synth.triggerRelease();
      synth2.triggerRelease();
      window.removeEventListener("devicemotion", handleMotion);
      is_running = false;

  
    }else if (this.className == 'is-playing2')
        
    {

      this.className = "is-playing";
      this.innerHTML = "Synth 2: ON";
      synth.triggerRelease();
      synth2.triggerAttack("C4"); 
      window.addEventListener("devicemotion", handleMotion);
      is_running = true;  
  
    }else{

      this.className = "is-playing2";
      this.innerHTML = "Synth 1: ON";
      synth2.triggerRelease();
      synth.triggerAttack("C4"); 
      window.addEventListener("devicemotion", handleMotion);
      is_running = true;    
  
    }}
    );
```
</a>



<a id="inverse_button">

## Inverse button

The inverse button gives the variable _inverse_ a boolean value of false or true. By default, inverse is set to _true_, and the Inverse button is _on_. Inverse means that the mapping of the gain, among others, is opposite of the more common and intuitive way of thinking about gain; i.e. that the gain will increase if you put in more energy. The inverted mapping can be turned off and on by clicking this button.

``` javascript

    // Switch between inverted and non-inverted volume-control, 
    // and visual feedback indicated by the opacity of the element in GUI
    if (inverse == false)
    gainNode.gain.rampTo(newAcc2, 0.1),
    elem.style.opacity = newAcc2;
    else
    // more smooth change of volume:
    gainNode.gain.rampTo(newAcc, 0.1),
    elem.style.opacity = newAcc;

  document.getElementById("button2").addEventListener("click", function(){
  
    if(this.className == 'is-playing'){
      this.className = "";
      this.innerHTML = "Inverse: ON"
      inverse = true;
  
    }else{
      this.className = "is-playing";
      this.innerHTML = "Inverse: OFF";
      inverse = false;
  
    }}
    ); 
```

</a> 


<a id="scale">

## Scale

By using the scale button, the user can select between three different scales, a pentatone scale, a major scale and a whole tone scale.

``` javascript

document.getElementById("scaleButton1").addEventListener("click", function(){

    if (this.className == 'is-playing')
      
    {
      this.className = "is-playing2";
      this.innerHTML = "Penta Scale";
      scaleSelect = ["G1", "A1","C2", "D2", "F2", "G2", "A2","C3", "D3", "F3", "G3", "A3","C4", "D4", "F4", "G4", "A4", "C5", "D5", "F5", "G5", "A5", "C6"];
 

    }else if (this.className == 'is-playing2')
        
    {
      this.className = "";
      this.innerHTML = "whole note Scale";
      scaleSelect = ["C2", "D2", "E2", "Gb2", "Ab2", "Bb2", "C3", "D3", "Gb3", "Ab3", "Bb3", "C4", "D4", "E4", "Gb4", "Ab4", "Bb4", "C5", "D5", "E5", "Gb5", "Ab5", "Bb5", "C6"];
  
    }else{
      this.className = "is-playing";
      this.innerHTML = "Major Scale"
      scaleSelect = ["C2", "D2", "E2", "F2", "G2", "A2", "B2", "C3", "D3", "E3", "F3", "G3", "A3", "B3", "C4", "D4", "E4", "F4", "G4", "A4", "B4", "C5", "D5", "E5", "F5"];
  }}
  ); 
```

The pitchShift function allows the given instrument to be played on a selected scale.

``` javascript
function pitchShift (pitch, instrument, scale) {
  // const intervalChange = 1;
//   const points = Math.floor(pitch / intervalChange);
const points = pitch;

  if (points >= 20)
  instrument.frequency.value = scale[19];
  else if (points >= 19)
  instrument.frequency.value = scale[18];
  else if (points >= 18)
  instrument.frequency.value = scale[17];
  else if (points >= 17)
  instrument.frequency.value = scale[16];
  else if (points >= 16)
  instrument.frequency.value = scale[15];
  else if (points >= 15)
  instrument.frequency.value = scale[14];
  else if (points >= 14)
  instrument.frequency.value = scale[13];
  else if (points >= 13)
  instrument.frequency.value = scale[12];
  else if (points >= 12)
  instrument.frequency.value = scale[11];
  else if (points >= 11)
  instrument.frequency.value = scale[10];
  else if (points >= 10)
  instrument.frequency.value = scale[9];
  else if (points >= 9)
  instrument.frequency.value = scale[8];  
  else if (points >= 8)
  instrument.frequency.value = scale[7];
  else if (points >= 7)
  instrument.frequency.value = scale[6];
  else if (points >= 6)
  instrument.frequency.value = scale[5];
  else if (points >= 5)
  instrument.frequency.value = scale[4];
  else if (points >= 4)
  instrument.frequency.value = scale[3];
  else if (points >= 3)
  instrument.frequency.value = scale[2];
  else if (points >= 2)
  instrument.frequency.value = scale[1]; 
  else if (points >= 1)
  instrument.frequency.value = scale[0];
      
}

```

the accelerationIncludingGravity on the y-axis decides the value of the scale.

``` javascript

    let pitchWheel = event.accelerationIncludingGravity.y;

    // Pitch and scale functions
    // Will give a range from 0-20
    pitchWheel = (pitchWheel * -1) + 10;

    pitchShift(pitchWheel, synth, scaleSelect);
    pitchShift(pitchWheel, synth2, scaleSelect);
```
</a> 