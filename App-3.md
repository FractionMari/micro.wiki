<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro3diagram.png" width="70%"></img> 


### Content
* <a href="#brief_description">Brief Description version 1.0</a>
* <a href="#top_navigator">Top navigator</a>
* <a href="#help_button">Help button</a> 
* <a href="#effects">Effect buttons</a> 
* <a href="#start">Start button / Loop activator</a>
* <a href="#inverse_button">Inverse button</a> 
* <a href="#scale">Scale</a> 

<a id="brief_description">

### Brief Description version 1.0

**Input:**

event.accelerationIncludingGravity + event.acceleration

**Sound Engine:**

<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/audio3Diagram.png" width="40%"></img> 


**Visual Feedback:**

A pink dot which moves inside the “microwave oven” in sync with the tilting of the phone. The dot’s opacity is mapped to the gain volume of the synth. The window of the microwave oven is divided in grids that represent thresholds that activate different instruments and components of the loop 

**Control:**

* Button to start/stop the handle motion events and switch between 3 different loops
* Button to switch between inverted and non-inverted mapping mode
* 3 buttons to connect/disconnect loops with 3 different effects
* Sensor control: Instrument activation on the y axis, effects on the x axis. Speed of movement is mapped to the volume.

</a>


<a id="top_navigator">

## Top Navigator

The top navigator menu to easily be able to switch between the apps. The active tab is classed as "active" and will appear in a different colour. 

``` html
 <div class="topnav">
    <a href="./index.html">App 1</a>
    <a href="./prototype2.html"> App 2</a>
    <a class="active" href="./prototype3.html">App 3</a>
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
        <br>
       (NB: be prepared that it might take some time to load the sounds):
          <div class="dots">
    
            <li> This app must be used on a phone/tablet</li>
            <li> Tap the button to start (tap it again to switch between different loops)</li>
            <li> Tilt your phone to control the loops</li>
            <li> The volume decreases when you move your phone. Use the Inverse button to get an opposite effect. </li>
            <li> Add more effects to the left ---></li>
      </div>
      </p>
    </div> 
```

See [App 1](https://github.com/FractionMari/micro/wiki/App-1/#help-button) for more information.
</a>


<a id="effects">

## Effects

The effect buttons are created so you can connect and disconnect the synth with the effects by clicking the same button. 
The three effects used are 
- ping pong delay (effectButton1)
- phaser (effectButton2)
- autoFilter (effectButton3).

The effects are taken from the [Tone.js](https://tonejs.github.io/) library. Read more about the use of Tone.js in our <a href="Tone.js">Tone.js page.</a>
 
**Example:**

``` javascript
    document.getElementById("effectButton1").addEventListener("click", function(){

      if (this.className == 'is-playing')
        
      {
        this.className = "";
        this.innerHTML = "FX1: OFF"
        player.disconnect(pingPong);
        player2.disconnect(pingPong);
        player3.disconnect(pingPong);
        player4.disconnect(pingPong);
        //player5.connect(pingPong);
        player1_2.disconnect(pingPong);
        player2_2.disconnect(pingPong);
        player3_2.disconnect(pingPong);
        player4_2.disconnect(pingPong);
        player5_2.disconnect(pingPong);
      
}else{
  this.className = "is-playing";
  this.innerHTML = "FX1: ON";

  player.connect(pingPong);
  player2.connect(pingPong);
  player3.connect(pingPong);
  player4.connect(pingPong);
  //player5.connect(pingPong);
  player1_2.connect(pingPong);
  player2_2.connect(pingPong);
  player3_2.connect(pingPong);
  player4_2.connect(pingPong);
  player5_2.connect(pingPong);


}}
); 
```

</a> 


<a id="start">

## Press to start/ Loops button

</a>


<a id="inverse_button">

## Inverse button

The inverse button gives the variable _inverse_ a boolean value of false or true. By default, inverse is set to _true_, and the Inverse button is _on_. Inverse means that the mapping of the gain, among others, is opposite of the more common and intuitive way of thinking about gain; i.e. that the gain will increase if you put in more energy. The inverted mapping can be turned off and on by clicking this button.

The idea and function of the inverse button in app 3 is pretty much the same as in app 1. Read more about the inverse function [here](https://github.com/FractionMari/micro/wiki/App-1/#inverse_button).
</a> 