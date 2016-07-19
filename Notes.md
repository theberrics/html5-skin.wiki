# Changes to React Components

### adScreen.js

js/views/adScreen.js ~ line 18

    if(!this.isMobile) {
        this.props.skinConfig.adScreen.showAdMarquee = true;
        this.props.controller.state.showAdMarquee = true;
    }

Force the ad panel info to show on the ad screen.

### controlBar.js

js/components/controlBar.js ~ line 215

    this.props.controller.state.volumeState.volumeSliderVisible = true;
    volumeControls = this.props.controller.state.volumeState.volumeSliderVisible ? volumeSlider : null;

Force the volume slider to display on desktop.


### utils.js

js/components/utils.js ~ line 262

    highlight: function(target, opacity, color) {
        // target.style.opacity = opacity;
        // target.style.color = color;
        // target.style.WebkitFilter = "drop-shadow(0px 0px 3px rgba(255,255,255,0.8))";
        // target.style.filter = "drop-shadow(0px 0px 3px rgba(255,255,255,0.8))";
        // target.style.msFilter = "progid:DXImageTransform.Microsoft.Dropshadow(OffX=0, OffY=0, Color='#fff')";
    }

Remove hover glow from buttons in control bar on Chrome.