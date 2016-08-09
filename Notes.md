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

### controlBar.js

js/components/controlBar.js ~ line 215

    this.props.controller.state.volumeState.volumeSliderVisible = true;
    volumeControls = this.props.controller.state.volumeState.volumeSliderVisible ? volumeSlider : null;

Force the volume slider to display on desktop.


### sharePanel.js

js/components/sharePanel.js ~ line 80

        handleFacebookClick: function() {
        var facebookUrl = "http://www.facebook.com/sharer.php";
        if(typeof this.props.skinConfig.extras !== 'undefined') {
        facebookUrl += "?u=" + encodeURIComponent(this.props.skinConfig.extras.shareLink);
        } else {
        facebookUrl += "?u=" + encodeURIComponent(location.href);
        }
        window.open(facebookUrl, "facebook window", "height=315,width=780");
    },

    handleTwitterClick: function() {
        var twitterUrl = "https://twitter.com/intent/tweet";
        twitterUrl += "?text=" + encodeURIComponent(this.props.contentTree.title+": ");
        if(typeof this.props.skinConfig.extras !== 'undefined') {
        twitterUrl += "&url=" + encodeURIComponent(this.props.skinConfig.extras.shareLink);
        } else {
        twitterUrl += "&url=" + encodeURIComponent(location.href);
        }
        window.open(twitterUrl, "twitter window", "height=300,width=750");
    },

Dynamically set share link per video; via inline skin config.

### playingScreen.js

js/views/playingScreen.js ~ line 20

    getInitialState: function() {
        this.isMobile = this.props.controller.state.isMobile;
        this.browserSupportsTouch = this.props.controller.state.browserSupportsTouch;
        return {
            controlBarVisible: false,
            timer: null
        };
    },

Hide control bar on initial playback. (More noticeable on splash, where video auto plays)

### adScreen.js

js/views/adScreen.js ~ line 20

    getInitialState: function() {
        this.isMobile = this.props.controller.state.isMobile;
        if(!this.isMobile) {
            this.props.skinConfig.adScreen.showAdMarquee = true;
            this.props.controller.state.showAdMarquee = true;
        }
        return {
            controlBarVisible: false,
            timer: null
        };
    },

Hide control bar on initial playback. (More noticeable on splash, where video auto plays)