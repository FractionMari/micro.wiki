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