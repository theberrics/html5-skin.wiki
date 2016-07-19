# Changes to JS Components

### adScreen.js

line 18
`if(!this.isMobile) {
        this.props.skinConfig.adScreen.showAdMarquee = true;
        this.props.controller.state.showAdMarquee = true;
    }`

force ad panel info to show on ad screen

### controlBar.js

line 215
`this.props.controller.state.volumeState.volumeSliderVisible = true;
volumeControls = this.props.controller.state.volumeState.volumeSliderVisible ? volumeSlider : null;`

force volume slider on desktop
