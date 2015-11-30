# material-colorpicker
A simple, minimalistic and beautiful color picker for Android 4.1+ devices.The library is a clone of the repo https://github.com/4k3R/material-color-picker.

# Features

    Get Hex & RGB color codes
    Set color using RGB values and get HEX codes
    Uses Android Lollipop's setStatusBarColor() to set color of status bar (Notification bar) which changes with change in color palette
    Separate UI for portrait and landscape devices
    Support for pre-lollipop devices
![Portrait Dialog](http://geekninja.co.in/Screenshot_2015-11-30-08-35-55.png)
Design inspired from [Dribble](https://dribbble.com/shots/1858968-Material-Design-colorpicker?list=following&offset=4) by Lucas Bonomi
# Usage
` ColorPicker cp= new ColorPicker(DrawActivity.this, 255, 255, 255);
  cp.setCallbackListener(new ColorPicker.Callback() {
            @Override
            public void onSet(int color) {
               // Do whatever you want with the color`

                cp.dismiss();
            }
        });`
