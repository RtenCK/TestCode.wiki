Code for streamelements chat


HTML:
<script src="//cdnjs.cloudflare.com/ajax/libs/blueimp-md5/2.12.0/js/md5.min.js"></script>
<div class="main-container"></div>

CSS:
@import url('https://fonts.googleapis.com/css2?family={{messageFont}}:wght@{{messageWeight}}&display=swap');
@import url('https://fonts.googleapis.com/css2?family={{usernameFont}}:wght@{{usernameWeight}}&display=swap');
@import url('https://fonts.googleapis.com/css2?family={{messageFont}}&display=swap');
@import url('https://fonts.googleapis.com/css2?family={{usernameFont}}&display=swap');
/*variables*/
.main-container
{
    /*EVENTS*/
    --color-event-header: #247CE6;
    --color-event-content: #34b3fd;
    --color-event-title: black;
    --color-event-username: black;
    --color-event-message: black;
    

    --font-event-title: "{{cardTitleFontLocal}}", "{{cardTitleFont}}", sans-serif;
    --font-event-username: "{{cardUsernameFontLocal}}", "{{cardUsernameFont}}", sans-serif;
    --font-event-message: "{{cardMessageFontLocal}}", "{{cardMessageFont}}", sans-serif;

    --font-event-title-weight: {{cardTitleWeight}};
    --font-event-username-weight: {{cardUsernameWeight}};
    --font-event-message-weight: {{cardMessageWeight}};

    --font-event-title-size: {{cardTitleSize}}px;
    --font-event-username-size: {{cardUsernameSize}}px;
    --font-event-message-size: {{cardMessageSize}}px;

    --border-radius-event: {{cardRoundness}}px;

    --icon-event-size: {{cardIconSize}}px;


    --poof-size: {{bubbleTailSize}}px;
    --poof-distance: {{bubbleTailDistance}}px;
}

.main-container{
    flex-direction: column;
    justify-content: flex-end;
    align-items: flex-start;
    align-content: flex-start;
    height:100%;
    width: 100%;

    padding-left: var(--poof-distance);
    padding-right: var(--poof-distance);
    padding-bottom: 2em;

    box-sizing: border-box;
    display:{{alignMessages}};    
}


.message-row{
    position: relative;
    
    width:100%;
    min-width: 100%;
    
    float: left;

    background-color:transparent;
    vertical-align: baseline;    

    margin-top: {{messageMargin}}px;
}

.right.message-row
{    
    float: right;
}

.message-bubble
{
    position: relative;
    z-index: -1;
    padding-left: 8px;
    padding-right: 8px;
    display: inline-block;
    
    text-align: left;
    width: fit-content;
    height: fit-content;
    max-width: 100%;
    overflow: visible;

    animation-name: {{bubbleAnimationName}}Left;
    animation-duration: {{bubbleAnimationDuration}}s;
    animation-fill-mode: forwards;
    animation-timing-function: ease-out;

    box-sizing: border-box;
    float: left;
}

.right .message-bubble
{
    text-align: right;
    float: right;
    animation-name: {{bubbleAnimationName}}Right;
}


.badge{
    vertical-align: baseline;
    display:inline;
    height: 0.8em;   
    width: auto;
}

.user-box{
    position: relative;
    display: block;
    z-index: 1;
    float: left;
    clear: both;
    
    box-sizing: border-box;
    background: {{usernameBg}};
    border-radius: {{usernameRoundness}}px;
    padding-top: 0.15em;
    padding-bottom: 0.2em;
    padding-left: 0.5em;
    padding-right: 0.5em;
    width: fit-content;

    left: {{usernamePosX}}px;
    right: auto;
    bottom: {{usernamePosY}}px;

    transform-origin: bottom left;

    animation-name: userRotate;
    animation-duration: {{bubbleAnimationDuration}}s;    
    animation-fill-mode: forwards;
    animation-timing-function: ease-out;

    color: {{usernameColor}};
    font-family: '{{usernameFontLocal}}','{{usernameFont}}', sans-serif;
    font-size:{{usernameSize}}px;    
    font-weight: {{usernameWeight}};
}

.broadcaster .user-box
{
    background: {{broadcasterUsernameBg}};
    color: {{broadcasterUsernameColor}};
}

.mod .user-box
{
    background: {{modUsernameBg}};
    color: {{modUsernameColor}};
}

.vip .user-box
{
    background: {{vipUsernameBg}};
    color: {{vipUsernameColor}};
}

.artist .user-box
{
    background: {{artistUsernameBg}};
    color: {{artistUsernameColor}};
}

.right .user-box
{
    right: {{usernamePosX}}px;
    left: auto;
    float: right;
    text-align: right;
    transform-origin: bottom right;
    animation-name: userRotateR;
}

@keyframes userRotate {
    0%{transform: rotate(0deg);}
    100%{transform: rotate(-{{usernameTilt}}deg);}
}
@keyframes userRotateR {
    0%{transform: rotate(0deg);}
    100%{transform: rotate({{usernameTilt}}deg);}
}

.user-box > span{
    font-weight: 700;
    margin-right: .5em;
    font-size:{{usernameSize}}px;
}

.user-message{
    position: relative;
    display: block;
    overflow:visible;

    z-index: 0;
    padding-left: 1em;
    padding-right: 1em;
    padding-top: .5em;
    padding-bottom: .5em;

    margin-left: 0;
    margin-right: 0;
    box-sizing: border-box;

    width: fit-content;
    max-width: 100%;

    border-radius: {{bubbleRoundness}}px;
    line-height: 1.4;
    min-height: {{emoteSize}}px;
    float: left;
    clear: both;

    background-color: {{backgroundColor}};
    color: {{messageColor}};
    font-family: '{{messageFontLocal}}', '{{messageFont}}', sans-serif;

    font-size:{{messageSize}}px;
    word-wrap: break-word;
    font-weight: {{messageWeight}};
}

.broadcaster .user-message
{
    background-color: {{broadcasterBackgroundColor}};
    color: {{broadcasterMessageColor}};
}
.mod .user-message
{
    background-color: {{modBackgroundColor}};
    color: {{modMessageColor}};
}
.vip .user-message
{
    background-color: {{vipBackgroundColor}};
    color: {{vipMessageColor}};
}
.artist .user-message
{
    background-color: {{artistBackgroundColor}};
    color: {{artistMessageColor}};
}

.right .user-message
{
    float: right;    
    margin-right: 0;
    margin-left: 0;
}

.thonk, .thonk2
{    
    position: absolute;
    width: var(--poof-size);
    height: var(--poof-size);
    z-index: -1;
    bottom: 0;
    left: 0;
    right: auto;
    transform-origin: center;

    background-size: contain;
    background-repeat: no-repeat;
    background-image: url("data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8' standalone='no'%3F%3E%3C!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'%3E%3Csvg width='100%25' height='100%25' viewBox='0 0 19 17' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'%3E%3Cpath fill='{{backgroundColor}}' d='M3.724,3.37c1.123,-2.007 3.304,-3.37 5.808,-3.37c3.577,0 6.494,2.781 6.612,6.25c1.161,1.036 1.891,2.544 1.891,4.221c0,3.123 -2.536,5.659 -5.659,5.659c-0.974,0 -1.89,-0.246 -2.69,-0.68c-0.892,0.436 -1.893,0.68 -2.951,0.68c-3.717,0 -6.735,-3.018 -6.735,-6.735c0,-2.635 1.517,-4.919 3.724,-6.025Z'/%3E%3C/svg%3E");
    animation-duration: 2s;
    animation-fill-mode: both;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}
.right .thonk, .right .thonk2
{
    left: auto;
    right: 0;
}

.broadcaster .thonk, .broadcaster .thonk2
{
    background-image: url("data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8' standalone='no'%3F%3E%3C!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'%3E%3Csvg width='100%25' height='100%25' viewBox='0 0 19 17' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'%3E%3Cpath fill='{{broadcasterBackgroundColor}}' d='M3.724,3.37c1.123,-2.007 3.304,-3.37 5.808,-3.37c3.577,0 6.494,2.781 6.612,6.25c1.161,1.036 1.891,2.544 1.891,4.221c0,3.123 -2.536,5.659 -5.659,5.659c-0.974,0 -1.89,-0.246 -2.69,-0.68c-0.892,0.436 -1.893,0.68 -2.951,0.68c-3.717,0 -6.735,-3.018 -6.735,-6.735c0,-2.635 1.517,-4.919 3.724,-6.025Z'/%3E%3C/svg%3E");
}
.mod .thonk, .mod .thonk2
{
    background-image: url("data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8' standalone='no'%3F%3E%3C!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'%3E%3Csvg width='100%25' height='100%25' viewBox='0 0 19 17' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'%3E%3Cpath fill='{{modBackgroundColor}}' d='M3.724,3.37c1.123,-2.007 3.304,-3.37 5.808,-3.37c3.577,0 6.494,2.781 6.612,6.25c1.161,1.036 1.891,2.544 1.891,4.221c0,3.123 -2.536,5.659 -5.659,5.659c-0.974,0 -1.89,-0.246 -2.69,-0.68c-0.892,0.436 -1.893,0.68 -2.951,0.68c-3.717,0 -6.735,-3.018 -6.735,-6.735c0,-2.635 1.517,-4.919 3.724,-6.025Z'/%3E%3C/svg%3E");
}
.vip .thonk, .vip .thonk2
{
    background-image: url("data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8' standalone='no'%3F%3E%3C!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'%3E%3Csvg width='100%25' height='100%25' viewBox='0 0 19 17' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'%3E%3Cpath fill='{{vipBackgroundColor}}' d='M3.724,3.37c1.123,-2.007 3.304,-3.37 5.808,-3.37c3.577,0 6.494,2.781 6.612,6.25c1.161,1.036 1.891,2.544 1.891,4.221c0,3.123 -2.536,5.659 -5.659,5.659c-0.974,0 -1.89,-0.246 -2.69,-0.68c-0.892,0.436 -1.893,0.68 -2.951,0.68c-3.717,0 -6.735,-3.018 -6.735,-6.735c0,-2.635 1.517,-4.919 3.724,-6.025Z'/%3E%3C/svg%3E");
}
.artist .thonk, .artist .thonk2
{
    background-image: url("data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8' standalone='no'%3F%3E%3C!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'%3E%3Csvg width='100%25' height='100%25' viewBox='0 0 19 17' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'%3E%3Cpath fill='{{artistBackgroundColor}}' d='M3.724,3.37c1.123,-2.007 3.304,-3.37 5.808,-3.37c3.577,0 6.494,2.781 6.612,6.25c1.161,1.036 1.891,2.544 1.891,4.221c0,3.123 -2.536,5.659 -5.659,5.659c-0.974,0 -1.89,-0.246 -2.69,-0.68c-0.892,0.436 -1.893,0.68 -2.951,0.68c-3.717,0 -6.735,-3.018 -6.735,-6.735c0,-2.635 1.517,-4.919 3.724,-6.025Z'/%3E%3C/svg%3E");
}



.thonk
{
    animation-name: thonk;
}
.thonk2
{
    animation-name: thonk2;
}

.right .thonk
{
    animation-name: thonkR;
}
.right .thonk2
{
    animation-name: thonk2R;
}

@keyframes thonk {
    0%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * -.75), calc(var(--poof-distance) * 0.75)) scale(0) rotate(45deg);
    }
    100%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * -0.15), calc(var(--poof-distance) * 0.25)) scale(.75) rotate(0);
    }
}
@keyframes thonk2 {
    0%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * -0.15), calc(var(--poof-distance) * 0.25)) scale(.75) rotate(0);
    }
    100%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * 1), calc(var(--poof-distance) * -0.5)) scale(1) rotate(-45deg);
    }
}
@keyframes thonkR {
    0%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * .75), calc(var(--poof-distance) * 0.75)) scale(0) rotate(-45deg);
    }
    100%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * 0.15), calc(var(--poof-distance) * 0.25)) scale(.75) rotate(0);
    }
}
@keyframes thonk2R {
    0%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * 0.15), calc(var(--poof-distance) * 0.25)) scale(.75) rotate(0);
    }
    100%
    {
        opacity: 1;
        transform: translate(calc(var(--poof-distance) * -1), calc(var(--poof-distance) * -0.5)) scale(1) rotate(45deg);
    }
}


.user-picture
{
    display: block;
    position: absolute;

    bottom: 0;
    right: 0;
    left: auto;
    transform-origin: center;
    transform: translate(50%, 25%) rotate({{picTilt}}deg);

    animation-name: userPicWiggle;
    animation-fill-mode: both;
    animation-timing-function: ease-out;
    animation-duration: {{bubbleAnimationDuration}}s;


    width: auto;
    height: {{pictureSize}}px;

}

.right .user-picture
{
    bottom: 0;
    right: auto;
    left: 0;
    animation-name: userPicWiggleR;
    transform: translate(-50%, 25%) rotate(-{{picTilt}}deg);
}

@keyframes userPicWiggle {
    0%{transform: translate(50%, 25%) rotate(0deg);}
    100%{transform: translate(50%, 25%) rotate({{picTilt}}deg);}
}

@keyframes userPicWiggleR {
    0%{transform: translate(-50%, 25%) rotate(0deg);}
    100%{transform: translate(-50%, 25%) rotate(-{{picTilt}}deg);}
}


.user-picture[src=""], .user-picture[src='unknown'], .user-picture[src="null"]{
    display: none;
}

.emote-only .emote
{    
    height: {{emoteOnlySize}}px;
}

.emote{
    height: {{emoteSize}}px;
    vertical-align: middle;
    background-repeat:no-repeat;
}

.action{
    font-style: italic;
}


@keyframes bubblePopLeft
{
    0%
    {
        transform: translateY(2em);
        opacity: 0;
    }

    100%
    {
        transform: none;
        opacity: 1;
    }
}
@keyframes bubblePopRight
{
    0%
    {
        transform: translateY(2em);
        opacity: 0;
    }

    100%
    {
        transform: none;
        opacity: 1;
    }
}

@keyframes bubblePop2Left
{
    0%
    {
        transform: translateY(2em);
    }

    100%
    {
        transform: none;
    }
}
@keyframes bubblePop2Right
{
    0%
    {
        transform: translateY(2em);
    }

    100%
    {
        transform: none;
    }
}

@keyframes bubbleScaleLeft
{
    0%
    {
        transform: scale(0);
        transform-origin: bottom left;
    }

    100%
    {
        transform: scale(1);
        transform-origin: bottom left;
    }
}

@keyframes bubbleScaleRight
{
    0%
    {
        transform: scale(0);
        transform-origin: bottom right;
    }

    100%
    {
        transform: scale(1);
        transform-origin: bottom right;
    }
}

.message-out .message-bubble, .message-out .event-bubble
{
    animation-name: msg-out;
    animation-duration: {{bubbleAnimationDuration}}s;
    animation-fill-mode: forwards;
    animation-timing-function: ease-out;
}


@keyframes msg-out
{
    0%
    {
        opacity: 1;
    }

    100%
    {
        opacity: 0;
    }
}


.event-card
{
    width: 100%;
    display: block;
    float: left;
    position: relative;
    margin-top: {{cardMargin}}px;
}

.event-bubble
{
    box-sizing: border-box;
    width: 100%;
    display: block;
    position: relative;
    overflow: hidden;

    margin-top: var(--event-margin);
    border-radius:var(--border-radius-event);
    transform-origin: bottom;
    animation-name: {{bubbleAnimationName}}Left;
    animation-duration: {{bubbleAnimationDuration}}s;
    animation-fill-mode: forwards;
    animation-timing-function: ease-out;
}


.event-header
{
    display: flex;
    flex-wrap: nowrap;
    flex-direction: row;
    padding: 0.8em 1.5em;
    background-color: var(--color-event-header);
}

.event-icon
{
    display: block;
    margin-right: calc(0.5em + {{cardIconRightMargin}}px);
}


.event-info
{   
    display: block;
    position: relative;
    height: fit-content;
    padding-bottom: 0.2em;
    margin: auto 0;
}

.event-title
{
    position: relative;
    display: block;        text-align: left;

    font-size: var(--font-event-title-size);
    font-family: var(--font-event-title);
    font-weight: var(--font-event-title-weight);
    color: var(--color-event-title);
}

.event-username
{
    text-align: left;
    font-size: var(--font-event-username-size);
    color: var(--color-event-username);
    font-family: var(--font-event-username);
    font-weight: var(--font-event-username-weight);
}

.event-content
{
    background-color: var(--color-event-content);
    padding: 0.6em 1.5em;
    padding-bottom: 1em;
}

.event-message
{
    text-align: left;
    font-size: var(--font-event-message-size);
    font-family: var(--font-event-message);
    font-weight: var(--font-event-message-weight);
    color: var(--color-event-message);
}


.event-icon-img
{
    width: var(--icon-event-size);
    height: auto;   
    top: 50%;
    position: relative;
    transform: translateY(-50%);
}


.event-icon-img[src=""], .event-icon-img[src='unknown'], .event-icon-img[src='undefined'], .event-icon-img[src="null"]{
    display: none;
}

JS:
let totalMessages = 0, messagesLimit = 0, removeSelector, addition, channelName, provider;
let useArtist = false, useVip = false, useMod = false, useBroadcaster = false;
let animationIn = 'none';
let animationOut = 'message-out';
let hideAfter = 60;
let hideCommands = "no";
let ignoredUsers = [];
let botNames = [];
let specialNames=[];
let specialPictures=[];
let thonk="";

let cheerCard = 
{
    use: false,
    title: "",
    subtext: "",
    minimum: 1,
    headerBg: "#FA485C",
    contentBg: "#FE8582",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    icon: "",
    class: "event-cheer"
}

let raidCard = 
{
    use: false,
    title: "",
    subtext: "",
    minimum: 1,
    headerBg: "#1D78E5",
    contentBg: "transparent",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "transparent",
    icon: "",
    class: "event-raid"
}

let tipCard = 
{
    use: false,
    title: "",
    subtext: "",
    minimum: 1,
    headerBg: "#03B198",
    contentBg: "#39DCB6",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    currency: "$",
    icon: "",
    class: "event-tip"
}

let newSubscribeCard = 
{
    use: false,
    title: "",
    subtext: "",
    icon: "",
    headerBg: "#7449D6",
    contentBg: "#837BE5",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    class: "event-sub event-sub-new"
}
let resubscribeCard = 
{
    use: false,
    title: "",
    subtext: "",
    icon: "",
    headerBg: "#7449D6",
    contentBg: "#837BE5",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    class: "event-sub event-sub-re"
}
let giftSubCard = 
{
    use: false,
    title: "",
    subtext: "",
    icon: "",
    headerBg: "#7449D6",
    contentBg: "#837BE5",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    class: "event-sub event-sub-gift"
}
let targetSubCard = 
{
    use: false,
    title: "",
    subtext: "",
    icon: "",
    headerBg: "#7449D6",
    contentBg: "#837BE5",
    colorTitle: "white",
    colorUsername: "white",
    colorMessage: "white",
    class: "event-sub event-sub-target"
}

let variations = 7;
let textVar = 0;
let emoteQuality = 1;

let leftRight = 0;

let picBroadcaster = "";
let picMod = "";
let picVip = "";
let picArtist = "";
let picSub = "";
let picNonsub = "";

let posBroadcaster = "right";
let posMod = "right";
let posViewer = "right";

let displayBadge = "none";
let displayPic = "none";




window.addEventListener('onEventReceived', function (obj) {
    console.log(obj.detail.event);
    if (obj.detail.event.listener === 'widget-button') {

        if (obj.detail.event.field === 'testMessage') {
            testMessage();
        }
        else if (obj.detail.event.field === 'testTipEvent') {
            addTipAlert(channelName, parseInt(Math.random()*100));
        }
        else if (obj.detail.event.field === 'testNewSubEvent') {
            addNewSubAlert(channelName);
        }
        else if (obj.detail.event.field === 'testResubEvent') {
            addResubAlert(channelName, parseInt(Math.random()*100))
        }
        else if (obj.detail.event.field === 'testGiftSubEvent') {
            addGiftSubAlert(channelName,  parseInt(Math.random()*100));
        }
        else if (obj.detail.event.field === 'testGiftSubTargetEvent') {
            addGiftSubTargetAlert(channelName, "someone");
        }
        else if (obj.detail.event.field === 'testCheerEvent') {
            addCheerAlert(channelName, parseInt(Math.random()*100));
        }
        else if (obj.detail.event.field === 'testRaidEvent') {
            addRaidAlert(channelName, parseInt(Math.random()*1000));
        }
        return;
    }
    if (obj.detail.listener === "delete-message") {
        const msgId = obj.detail.event.msgId;
        $(`.message-row[data-msgid=${msgId}]`).remove();
        return;
    } else if (obj.detail.listener === "delete-messages") {
        const sender = obj.detail.event.userId;
        $(`.message-row[data-sender=${sender}]`).remove();
        return;
    }

    if(obj.detail.listener === "tip-latest")
    {
        let evt = obj.detail.event;
        //process 
        let username = evt.displayName;
        if(username==undefined) username = evt.name;
        let amount = evt.amount;
        let message = evt.message;

        if(amount < tipCard.minimum) return;

        addTipAlert(username, amount,message);        
        return;
    }
    else if(obj.detail.listener === "cheer-latest")
    {
        let evt = obj.detail.event;
        //process 
        let username = evt.displayName;
        if(username==undefined) username = evt.name;
        let amount = evt.amount;
        let message = evt.message;
        if(amount < cheerCard.minimum) return;

        SE_API.cheerFilter(message).then(cheerResult => {
            addCheerAlert(username, amount, cheerResult);   
        });
     
        return;
    }
    else if(obj.detail.listener === "raid-latest")
    {
        let evt = obj.detail.event;
        //process 
        let username = evt.displayName;
        if(username==undefined) username = evt.name;
        let amount = evt.amount;
        if(amount < raidCard.minimum) return;

        addRaidAlert(username, amount);   
     
        return;
    }
    else if(obj.detail.listener === "subscriber-latest")
    {        
        let evt = obj.detail.event;
        //process 
        let username = evt.displayName;
        if(username==undefined) username = evt.name;
        let amount = evt.amount;
        let bulkGifted = evt.bulkGifted;
        let sender = evt.sender;
        let isCommunityGift = false;
        isCommunityGift = evt.isCommunityGift;
        let message = evt.message;

        let gifted = false;
        gifted = evt.gifted;

        if(isCommunityGift)return;

        if(bulkGifted)
        {
            addGiftSubAlert(username, amount, message);
        }
        else if(gifted)
        {
            addGiftSubTargetAlert(sender, username, message);
        }
        else if(amount>1)
        {
            addResubAlert(username,amount, message);
        }
        else
        {
            addNewSubAlert(username, message);
        }

        return;
    }    

    if (obj.detail.listener !== "message") return;
    let data = obj.detail.event.data;
    if (data.text.startsWith("!") && hideCommands === "yes") return;
    if (ignoredUsers.indexOf(data.nick) !== -1) return;
    let message = attachEmotes(data);
    let badges = "", badge;

    let isOneEmote = false;
    if(data.text.split(" ").length==1)isOneEmote = true;
    
    let role = "";
    let subBadge = "";
    let isArtist = false;
    
    if (botNames.indexOf(data.nick) !== -1)
    {
        role = "bot";
    }    
    else if(data.tags["badges"])
    {        
        if(data.tags["badges"].includes("broadcaster"))
        {
            role = "broadcaster";
        }
        else if(data.tags["badges"].includes("mod"))
        {
            role = "mod";
        }
        else if(data.tags["badges"].includes("vip"))
        {
            role = "vip";
        }
        else if(data.tags["badges"].includes("subscriber") || data.tags["badges"].includes("founder"))
        {
            role = "subscriber";            
        }

        
        if(data.tags["badges"].includes("artist-badge"))
        {
            isArtist = true;
        } 
    }

    for (let i = 0; i < data.badges.length; i++) {
        badge = data.badges[i];
        if(badge.type == "subscriber" || badge.type == "founder")
        {
            subBadge = badge.url;
        }
        
        if(displayBadge == "visible")
        {
            badges += `<img alt="" src="${badge.url}" class="badge"> `;
        }
    }
    
    let username = data.displayName;
    
    let isHighlight = data.tags['msg-id']=="highlighted-message";    

    addMessage(username, badges, message, data.isAction, data.userId, data.msgId, role ,isHighlight, isArtist, subBadge, isOneEmote);
});

window.addEventListener('onWidgetLoad', function (obj) {
    const fieldData = obj.detail.fieldData;
    
    hideAfter = fieldData.hideAfter;
    messagesLimit = fieldData.messagesLimit;
    hideCommands = fieldData.hideCommands;
    channelName = obj.detail.channel.username;

    picBroadcaster = fieldData.pictureBroadcaster;
    picMod = fieldData.pictureMod;
    picVip = fieldData.pictureVip;
    picSub = fieldData.pictureSub;
    picArtist = fieldData.pictureArtist;
    picNonsub = fieldData.pictureNonsub;

    posBroadcaster = fieldData.positionBroadcaster;
    posMod = fieldData.positionMod;
    posViewer = fieldData.positionViewer;
    emoteQuality = fieldData.emoteQuality;
    
    useVip = fieldData.moreColorVip;
    useMod = fieldData.moreColorMod;
    useArtist = fieldData.moreColorArtist;
    useBroadcaster = fieldData.moreColorBroadcaster;

    displayBadge = fieldData.badgeDisplay;
    displayPic = fieldData.picDisplay;

    //EVENT DATA
    tipCard.use = fieldData.cardTipUse;
    tipCard.minimum = fieldData.cardTipMinimum;
    tipCard.title = fieldData.cardTipTitleText;
    tipCard.icon = fieldData.cardTipIcon;
    tipCard.currency = obj.detail.currency.symbol;

    tipCard.headerBg = fieldData.cardTipTitleBgColor;
    tipCard.contentBg = fieldData.cardTipBgColor;
    tipCard.colorUsername = fieldData.cardTipUsernameColor;
    tipCard.colorTitle = fieldData.cardTipTitleTextColor;
    tipCard.colorMessage = fieldData.cardTipMessageColor;


    cheerCard.use = fieldData.cardCheerUse;
    cheerCard.minimum = fieldData.cardCheerMinimum;
    cheerCard.title = fieldData.cardCheerTitleText;
    cheerCard.icon = fieldData.cardCheerIcon;

    cheerCard.headerBg = fieldData.cardCheerTitleBgColor;
    cheerCard.contentBg = fieldData.cardCheerBgColor;
    cheerCard.colorUsername = fieldData.cardCheerUsernameColor;
    cheerCard.colorTitle = fieldData.cardCheerTitleTextColor;
    cheerCard.colorMessage = fieldData.cardCheerMessageColor;

    
    raidCard.use = fieldData.cardRaidUse;
    raidCard.minimum = fieldData.cardRaidMinimum;
    raidCard.title = fieldData.cardRaidTitleText;
    raidCard.icon = fieldData.cardRaidIcon;

    raidCard.headerBg = fieldData.cardRaidTitleBgColor;
    raidCard.colorUsername = fieldData.cardRaidUsernameColor;
    raidCard.colorTitle = fieldData.cardRaidTitleTextColor;

    newSubscribeCard.use = fieldData.cardSubUse;
    newSubscribeCard.title = fieldData.cardSubNewTitleText;    
    newSubscribeCard.icon = fieldData.cardSubNewIcon;    
    newSubscribeCard.headerBg = fieldData.cardSubTitleBgColor;
    newSubscribeCard.contentBg = fieldData.cardSubBgColor;
    newSubscribeCard.colorUsername = fieldData.cardSubUsernameColor;
    newSubscribeCard.colorTitle = fieldData.cardSubTitleTextColor;
    newSubscribeCard.colorMessage = fieldData.cardSubMessageColor;

    resubscribeCard.use = fieldData.cardSubUse;
    resubscribeCard.title = fieldData.cardResubTitleText;
    resubscribeCard.icon = fieldData.cardResubIcon;
    resubscribeCard.headerBg = fieldData.cardSubTitleBgColor;
    resubscribeCard.contentBg = fieldData.cardSubBgColor;
    resubscribeCard.colorUsername = fieldData.cardSubUsernameColor;
    resubscribeCard.colorTitle = fieldData.cardSubTitleTextColor;
    resubscribeCard.colorMessage = fieldData.cardSubMessageColor;

    giftSubCard.use = fieldData.cardSubUse;
    giftSubCard.title = fieldData.cardGiftSubTitleText;
    giftSubCard.icon = fieldData.cardGiftSubIcon;
    giftSubCard.headerBg = fieldData.cardSubTitleBgColor;
    giftSubCard.contentBg = fieldData.cardSubBgColor;
    giftSubCard.colorUsername = fieldData.cardSubUsernameColor;
    giftSubCard.colorTitle = fieldData.cardSubTitleTextColor;
    giftSubCard.colorMessage = fieldData.cardSubMessageColor;

    targetSubCard.use = fieldData.cardSubUse;
    targetSubCard.title = fieldData.cardGiftSubTargetTitleText;
    targetSubCard.icon = fieldData.cardGiftSubTargetIcon;
    targetSubCard.headerBg = fieldData.cardSubTitleBgColor;
    targetSubCard.contentBg = fieldData.cardSubBgColor;
    targetSubCard.colorUsername = fieldData.cardSubUsernameColor;
    targetSubCard.colorTitle = fieldData.cardSubTitleTextColor;
    targetSubCard.colorMessage = fieldData.cardSubMessageColor;
    
    if(fieldData.useThonk)thonk= `<span class="thonk"></span>
        <span class="thonk2"></span>`;

    fetch('https://api.streamelements.com/kappa/v2/channels/' + obj.detail.channel.id + '/').then(response => response.json()).then((profile) => {
        provider = profile.provider;
    });
    if (fieldData.alignMessages === "block") {
        addition = "prepend";
        removeSelector = ".message-row:nth-child(n+" + (messagesLimit + 1) + ")"
    } else {
        addition = "append";
        removeSelector = ".message-row:nth-last-child(n+" + (messagesLimit + 1) + ")"
    }

    ignoredUsers = fieldData.ignoredUsers.toLowerCase().replace(" ", "").split(",");
    botNames = fieldData.botNames.toLowerCase().replace(" ", "").split(",");

    let specialPicAmount = 20;
    for(let i = 1; i<=specialPicAmount ; i++)
    {
        if(fieldData[`pictureSpecial${i}Name`])
        {
            specialNames.push(fieldData[`pictureSpecial${i}Name`].toLowerCase());
            specialPictures.push(fieldData[`pictureSpecial${i}`]);
        }
    }

    let autoTest = false;
    autoTest = fieldData.autoTest;
    if(autoTest)
    {
        autoTestMessage();
    }

    let autoTestEvents = false;
    autoTestEvents = fieldData.autoTestEvents;
    if(autoTestEvents)
    {     
        addTipAlert("Don", 69, "Monthly tax!");   
        addNewSubAlert("ForgAyt");
        let years = Math.floor(Math.random() * 24);
        addResubAlert("Toturn", years, `OMG ${years} years subscribing to ${channelName}! Love the vibes here!`);
        addGiftSubAlert("Deez", 69);
        addGiftSubTargetAlert("Off", "Someone");        
        addCheerAlert("ReadTheNames", 420, "WE WIDE wideVibe WE VIBE wideVibe");   
        addRaidAlert("Wowowow",1337);
    }


});


function attachEmotes(message) {
    let text = html_encode(message.text);
    let data = message.emotes;
    if (typeof message.attachment !== "undefined") {
        if (typeof message.attachment.media !== "undefined") {
            if (typeof message.attachment.media.image !== "undefined") {
                text = `${message.text}<img src="${message.attachment.media.image.src}">`;
            }
        }
    }
    return text
        .replace(
            /([^\s]*)/gi,
            function (m, key) {
                let result = data.filter(emote => {
                    return html_encode(emote.name) === key
                });
                if (typeof result[0] !== "undefined") {
                    let url = result[0]['urls'][emoteQuality];
                    return `<img class="emote" src="${url}"/>`;
                } else return key;
            }
        );
}

function html_encode(e) {
    return e.replace(/[<>"^]/g, function (e) {
        return "&#" + e.charCodeAt(0) + ";";
    });
}

function addMessage(username, badges, message, isAction, uid, msgId, role, isHighlight, isArtist, subBadge, isOneEmote) {
    totalMessages += 1;
    let actionClass = "";
    if (isAction) {
        actionClass = "action";
    }
    
/*TEMPLATE HTML HERE*/

let highlightClass ="";

if(isHighlight)
{
    highlightClass = "highlight";
}

let pos = posViewer;
let specialPic = "";
if(specialNames.indexOf(username.toLowerCase())!=-1)
{
    specialPic = specialPictures[specialNames.indexOf(username.toLowerCase())];
}



// decide picture

let pic = "";
if(displayPic == "custom")
{
    pic = picNonsub;

    if (role=="broadcaster")
    {
        pic = picBroadcaster;
    }
    else if(isArtist)
    {
        pic = picArtist;
    }
    else if (role=="mod")
    {
        pic = picMod;
    }
    else if (role=="vip")
    {
        pic = picVip;
    }
    else if (role=="subscriber")
    {
        pic = picSub;
    }    
    if(specialPic!="")
    {
        pic = specialPic;
    }
}
else if(displayPic == "subbadge")
{
    pic = subBadge
}

//position
if (role=="broadcaster")
{
    pos = posBroadcaster;
    if(!useBroadcaster) role = "";
}
else if (role=="mod")
{
    pos = posMod;
    if(!useMod) role = "";
}
else if(role == "vip")
{
    if(!useVip) role = "";
}
else 
{
    role = "";
}

if(isArtist && useArtist) role = "artist";

if(specialPic!="")
{
    pic = specialPic;
}

let oneEmote = "";
if(isOneEmote) oneEmote="emote-only";

var element = $.parseHTML(`
<div data-sender="${uid}" data-msgid="${msgId}" class="message-row animated ${highlightClass} ${role} ${pos}" id="msg-${totalMessages}">
    <div class="message-bubble">        
            <div class="user-box ${actionClass}">${badges} ${username}</div>
            <div class="user-message ${actionClass} ${oneEmote}">${message}
            <img class="user-picture" src="${pic}">
            </div>  
            ${thonk}
    </div>
</div> 
`);


    
    if (addition === "append") {
        if (hideAfter !== 999) {
            $(element).appendTo('.main-container').delay(hideAfter * 1000).queue(function () {
                $(this).removeClass(animationIn).addClass(animationOut).delay(1000).queue(function () {
                    $(this).remove()
                }).dequeue();
            });
        } else {
            $(element).appendTo('.main-container');
        }
    } else {
        if (hideAfter !== 999) {
            $(element).prependTo('.main-container').delay(hideAfter * 1000).queue(function () {
                $(this).removeClass(animationIn).addClass(animationOut).delay(1000).queue(function () {
                    $(this).remove()
                }).dequeue();
            });
        } else {
            $(element).prependTo('.main-container');
        }
    }

    if (totalMessages > messagesLimit) {
        removeRow();
    }
}

function removeRow() {
    if (!$(removeSelector).length) {
        return;
    }
    if (animationOut !== "none" || !$(removeSelector).hasClass(animationOut)) {
        if (hideAfter !== 999) {
            $(removeSelector).dequeue();
        } else {
            $(removeSelector).addClass(animationOut).delay(1000).queue(function () {
                $(this).remove().dequeue()
            });

        }
        return;
    }
    
    $(removeSelector).animate({
        
    }, 'slow', function () {
        $(removeSelector).remove();
    });
}



function addTipAlert(username, amount, message="")
{
    if(!tipCard.use) return;
    let title = tipCard.title;
    
    title = title.replace("<amount>",amount);
    title = title.replace("<currency>",tipCard.currency);

    addEvent(tipCard.class, title, username, message, tipCard);
}

function addCheerAlert(username, amount, message="")
{
    if(!cheerCard.use) return;
    let title = cheerCard.title;
    
    title = title.replace("<amount>",amount);

    addEvent(cheerCard.class, title, username, message, cheerCard);
}

function addRaidAlert(username, amount, message="")
{
    if(!raidCard.use) return;
    let title = raidCard.title;
    
    title = title.replace("<amount>",amount);

    addEvent(raidCard.class, title, username, message, raidCard);
}

function addNewSubAlert(username, message="")
{
    if(!newSubscribeCard.use) return;
    let title = newSubscribeCard.title;
    
    addEvent(newSubscribeCard.class, title, username, message, newSubscribeCard);
}

function addResubAlert(username, amount, message="")
{    
    if(!resubscribeCard.use) return;
    let title = resubscribeCard.title;
    
    title = title.replace("<amount>",amount);

    addEvent(resubscribeCard.class, title, username, message,  resubscribeCard);
}

function addGiftSubAlert(username, amount, message="")
{
    if(!giftSubCard.use) return;
    let title = giftSubCard.title;
    
    title = title.replace("<amount>",amount);

    addEvent(giftSubCard.class, title, username, message, giftSubCard);
}

function addGiftSubTargetAlert(username, target, message="")
{
    if(!targetSubCard.use) return;
    let title = targetSubCard.title;    

    title = title.replace("<target>",target);

    addEvent(targetSubCard.class, title, username, message, targetSubCard);
}

function addEvent(cls, title, username, message="", cardDetails)
{
    totalMessages += 1;
    
    let content = "";
    if(message.length>0)
    {
        content = `
        <div class="event-content">               
            <div class="event-message">${message}</div>
        </div>`;
    }

    let element = `
    <div class="event-card message-row ${cls}" id="msg-${totalMessages}" style="--color-event-header:${cardDetails.headerBg}; 
    --color-event-content:${cardDetails.contentBg}; --color-event-username:${cardDetails.colorUsername}; --color-event-title:${cardDetails.colorTitle}; --color-event-message:${cardDetails.colorMessage}">
        <div class="event-bubble">
            <div class="event-header">            
                <div class="event-icon"><img class="event-icon-img" src="${cardDetails.icon}"></div>
                <div class="event-info">
                    <div class="event-username">${username}</div>
                    <div class="event-title">${title}</div>
                </div>
            </div>
            ${content}
        </div>
    </div>
    `;

    if (addition === "append") {
        if (hideAfter !== 999) {
            $(element).appendTo('.main-container').delay(hideAfter * 1000).queue(function () {
                $(this).removeClass(animationIn).addClass(animationOut).delay(1000).queue(function () {
                    $(this).remove()
                }).dequeue();
            });
        } else {
            $(element).appendTo('.main-container');
        }
    } else {
        if (hideAfter !== 999) {
            $(element).prependTo('.main-container').delay(hideAfter * 1000).queue(function () {
                $(this).removeClass(animationIn).addClass(animationOut).delay(1000).queue(function () {
                    $(this).remove()
                }).dequeue();
            });
        } else {
            $(element).prependTo('.main-container');
        }
    }

    if (totalMessages > messagesLimit) {
        removeRow();
    }
}


let testMessages=
{    
    "auto":[
        {
            "username": "randomBleb",
            "badges": "",
            "message": "Hi!"
        },
        {
            "username": "randomSubscriber",
            "badges": "subscriber",
            "message": "This is a fake messages to make it easier designing a chat"
        },
        {
            "username": "randomVIP",
            "badges": "vip,subscriber",
            "message": "You can change the design by editing it in the settings on the left"
        },
        {
            "username": "randomModerator",
            "badges": "moderator,subscriber",
            "message": "Click the 'Test Message' button for more 4Head !"
        },
        {
            "username": "justoneemote",
            "badges": "subscriber",
            "message": "Jebaited"
        },
        {
            "username": "randomVIP",
            "badges": "vip",
            "message": "4Head 4Head 4Head"
        },
        {
            "username": "channelName",
            "badges": "broadcaster,subscriber,partner",
            "message": "Don't forget to uncheck the 'Auto Test' before you start streaming!!"
        },
        {
            "username": "chrone_co",
            "badges": "",
            "message": "If you need help you can contact me on twitter @chrone_co"
        }
    ],
    "message":[
        {
            "username": "randomBleb",
            "badges": "",
            "message": "How to send emotes?"
        },
        {
            "username": "randomSubscriber",
            "badges": "subscriber",
            "message": "just subscribe 4Head"
        },
        {
            "username": "myCoolModerator",
            "badges": "moderator",
            "message": "4Head"
        },
        {
            "username": "channelName",
            "badges": "broadcaster,subscriber,partner",
            "message": "don't jebait Jebaited"
        },
        {
            "username": "mynameissolongimustbecool",
            "badges": "",
            "message": "HUH!?"
        },
        {
            "username": "ispamlongmessages",
            "badges": "subscriber,vip",
            "message": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
        },
        {
            "username": "channelName",
            "badges": "broadcaster,subscriber,partner",
            "message": "Don't spam!!!"
        },
    ],
    "badgesRender": {
       "subscriber": {
            type: "subscriber",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/5d9f2208-5dd8-11e7-8513-2ff4adfae661/3",
            description: "Moderator"
        },
        "broadcaster":{
            type: "broadcaster",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/5527c58c-fb7d-422d-b71b-f309dcb85cc1/3",
            description: "Broadcaster"
        }, 
        "subscriber": {
            type: "subscriber",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/5d9f2208-5dd8-11e7-8513-2ff4adfae661/3",
            description: "Moderator"
        },
        "partner":{
            type: "partner",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/d12a2e27-16f6-41d0-ab77-b780518f00a3/3",
            description: "Verified"
        },
        "moderator":{
            type: "moderator",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/3267646d-33f0-4b17-b3df-f923a41db1d0/3",
            description: "Moderator"
        },
        "vip":{
            type: "vip",
            version: "1",
            url: "https://static-cdn.jtvnw.net/badges/v1/b817aba4-fad8-49e2-b88a-7cc744dfa6ec/3",
            description: "VIP"
        }
    }
};


function autoTestMessage()
{

    testMessages.auto.forEach(m => 
        {            
            let badgesRender = [];
            if(m.badges.length>=1)
            {
                let b = m.badges.split(',');
                b.forEach(element => {
                    
                    badgesRender.push(testMessages.badgesRender[element]);
                });
            }            
            pushTestMessage(m.username, m.badges, m.message, badgesRender);
        });
}

function testMessage()
{
    let variations = testMessages.message.length;
    textVar=(textVar)%variations;   
    
    let mesg = testMessages.message[textVar];    
    let badgesRender = [];
    if(mesg.badges.length>=1)
    {
        let b = mesg.badges.split(',');
        b.forEach(element => {
            badgesRender.push(testMessages.badgesRender[element]);
        });
    }    

    textVar++;
    pushTestMessage(mesg.username, mesg.badges, mesg.message, badgesRender);
}

function pushTestMessage(username, badges, message, badgesRender)
{
    if(username == "channelName")
    {
        username = channelName;
    }
    let emulated = new CustomEvent("onEventReceived", {
        detail: {
            listener: "message", event: {
                service: "twitch",
                data: {
                    time: Date.now(),
                    tags: {
                        "badge-info": "",
                        badges: badges,
                        color: "#5B99FF",
                        "display-name": "StreamElements",
                        emotes: "25:46-50",
                        flags: "",
                        id: "43285909-412c-4eee-b80d-89f72ba53142",
                        mod: "1",
                        "room-id": "85827806",
                        subscriber: "0",
                        "tmi-sent-ts": "1579444549265",
                        turbo: "0",
                        "user-id": "100135110",
                        "user-type": "mod"
                    },
                    nick: username,
                    userId: "100135110",
                    displayName: username,
                    displayColor: "#5B99FF",
                    badges: badgesRender,
                    channel: channelName,
                    text: message,
                    isAction: !1,
                    emotes: [{
                        type: "twitch",
                        name: "Jebaited",
                        id: "114836",
                        gif: !1,
                        urls: {
                            1: "https://static-cdn.jtvnw.net/emoticons/v2/114836/static/light/1.0",
                            2: "https://static-cdn.jtvnw.net/emoticons/v2/114836/static/light/2.0",
                            4: "https://static-cdn.jtvnw.net/emoticons/v2/114836/static/light/3.0"
                        },
                        start: 0,
                        end: 6
                    },{
                        type: "twitch",
                        name: "4Head",
                        id: "354",
                        gif: !1,
                        urls: {
                            1: "https://static-cdn.jtvnw.net/emoticons/v2/354/static/light/1.0",
                            2: "https://static-cdn.jtvnw.net/emoticons/v2/354/static/light/2.0",
                            4: "https://static-cdn.jtvnw.net/emoticons/v2/354/static/light/3.0"
                        },
                        start: 0,
                        end: 4
                    },{
                        type: "ffz",
                        name: "GOTTEM",
                        id: "557546",
                        gif: !1,
                        urls: {
                            1: "https://cdn.frankerfacez.com/emoticon/557546/1",
                            2: "https://cdn.frankerfacez.com/emoticon/557546/2",
                            4: "https://cdn.frankerfacez.com/emoticon/557546/4"
                        },
                        start: 46,
                        end: 50
                    }],
                    msgId: "43285909-412c-4eee-b80d-89f72ba53142"
                }
            }
        }
    });
    window.dispatchEvent(emulated);
}


Fields:
{
  "testMessage": {
    "type": "button",
    "label": "Test message",
    "value": "Test message",
    "group": "Test"
  },
    "autoTest": {
      "type": "checkbox",
      "label": "AutoTest Messages",
      "value": true,
      "group": "Test"
    },
    
    "testLabel0": {
      "type": "hidden",
      "label": "If some/all cards are not visible",
      "group": "Test"
    }, 
    "testLabel1": {
      "type": "text",
      "label": "It's probably disabled below",
      "value": "Turn it on each of the settings",
      "group": "Test"
    }, 
    "testTipEvent": {
      "type": "button",
      "label": "Test Tip",
      "value": "Test Tip",
      "group": "Test"
    },
    "testNewSubEvent": {
      "type": "button",
      "label": "Test New Subscriber",
      "value": "Test New Subscriber",
      "group": "Test"
    },
    "testResubEvent": {
      "type": "button",
      "label": "Test Resubscriber",
      "value": "Test Resubscriber",
      "group": "Test"
    },
    "testGiftSubEvent": {
      "type": "button",
      "label": "Test Gift Sub Community",
      "value": "Test Gift Sub Community",
      "group": "Test"
    },
    "testGiftSubTargetEvent": {
      "type": "button",
      "label": "Test Gift Sub Target",
      "value": "Test Gift Sub Target",
      "group": "Test"
    },
    
    "testCheerEvent": {
      "type": "button",
      "label": "Test Cheer Bits",
      "value": "Test Cheer Bits",
      "group": "Test"
    },
    "testRaidEvent": {
      "type": "button",
      "label": "Test Raid",
      "value": "Test Raid",
      "group": "Test"
    },

    "autoTestEvents": {
      "type": "checkbox",
      "label": "AutoTest Cards",
      "value": true,
      "group": "Test"
    },


  
  
  "messageMargin": {
    "type": "number",
    "label": "Message margin",
    "value": 8,
    "group": "Layout"
  },
  "bubbleRoundness": {
    "type": "number",
    "label": "Bubble roundness",
    "value": 28,
    "group": "Layout"
  },
  
  "badgeDisplay": {
    "label": "Display Badges beside username",
    "type": "dropdown",
    "value": "none",
    "options": {
      "visible": "Display",
      "none": "Hide"
    },
    "group": "Layout"
  },
  "usernameRoundness": {
    "type": "number",
    "label": "Username roundness",
    "value": 16,
    "group": "Layout"
  },
  "usernamePosX": {
    "type": "number",
    "label": "Username horizontal position",
    "value": -8,
    "group": "Layout"
  },  
  "usernamePosY": {
    "type": "number",
    "label": "Username vertical position",
    "value": -10,
    "group": "Layout"
  },  
  "usernameTilt": {
    "type": "slider",
    "label": "Username tilt",
    "value": 3,
    "min": 0,
    "max": 10,
    "steps": 1,
    "group": "Layout"
  },  
  

  "useThonk": {
    "type": "checkbox",
    "label": "Display bubble tail",
    "value": true,
    "group": "Layout"
  },
  "bubbleTailSize": {
    "type": "number",
    "label": "Bubble tail size",
    "value": 24,
    "group": "Layout"
  },
  "bubbleTailDistance": {
    "type": "number",
    "label": "Bubble tail distance",
    "value": 24,
    "group": "Layout"
  },
  "bubbleAnimationName": {
    "type": "dropdown",
    "label": "Bubble animation duration",
    "value": "bubblePop2",
    "options": {
      "bubblePop": "Slides",
      "bubblePop2": "Slides (w/o transparancy)",      
      "bubbleScale": "Boop"
    },
    "group": "Animation"
  },
  "bubbleAnimationDuration": {
    "type": "number",
    "label": "Bubble animation duration",
    "value": 0.6,
    "group": "Animation"
  },

  "positionBroadcaster": {
    "label": "Broadcaster's position",
    "type": "dropdown",
    "value": "right",
    "options": {
      "right": "Right",
      "left": "Left"
    },
    "group": "Message Position"
  },
  "positionMod": {
    "label": "Mod's position",
    "type": "dropdown",
    "value": "right",
    "options": {
      "right": "Right",
      "left": "Left"
    },
    "group": "Message Position"
  },
  "positionViewer": {
    "label": "Viewer's position",
    "type": "dropdown",
    "value": "right",
    "options": {
      "right": "Right",
      "left": "Left"
    },
    "group": "Message Position"
  },

  "picDisplay": {
    "type": "dropdown",
    "label": "Corner icon",
    "value": "subbadge",    
    "options": {
      "subbadge": "Subscriber's badge",
      "custom": "Custom",
      "none": "None"
    },
    "group": "Icon Setting"
  },
  "pictureSize": {
    "type": "number",
    "label": "Icon Size",
    "value": 28,
    "group": "Icon Setting"
  },
  "picTilt": {
    "type": "slider",
    "label": "Icon tilt",
    "value": 5,
    "min": 0,
    "max": 10,
    "steps": 1,
    "group": "Icon Setting"
  },  


  "pictureBroadcaster": {
    "type": "image-input",
    "label": "Broadcaster's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },
  "pictureMod": {
    "type": "image-input",
    "label": "Mod's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },
  "pictureVip": {
    "type": "image-input",
    "label": "VIP's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },
  "pictureArtist": {
    "type": "image-input",
    "label": "Artist's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },
  "pictureSub": {
    "type": "image-input",
    "label": "Subscriber's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },
  "pictureNonsub": {
    "type": "image-input",
    "label": "Non Subscriber's picture",
    "value": "",
    "group": "Custom Icon Upload"
  },

  
  "pictureSpecial1Name": {
    "type": "text",
    "label": "Special 1 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial1": {
    "type": "image-input",
    "label": "Special 1 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial2Name": {
    "type": "text",
    "label": "Special 2 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial2": {
    "type": "image-input",
    "label": "Special 2 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },    
  "pictureSpecial3Name": {
    "type": "text",
    "label": "Special 3 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial3": {
    "type": "image-input",
    "label": "Special 3 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial4Name": {
    "type": "text",
    "label": "Special 4 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial4": {
    "type": "image-input",
    "label": "Special 4 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial5Name": {
    "type": "text",
    "label": "Special 5 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial5": {
    "type": "image-input",
    "label": "Special 5 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial6Name": {
    "type": "text",
    "label": "Special 6 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial6": {
    "type": "image-input",
    "label": "Special 6 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial7Name": {
    "type": "text",
    "label": "Special 7 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial7": {
    "type": "image-input",
    "label": "Special 7 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial8Name": {
    "type": "text",
    "label": "Special 8 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial8": {
    "type": "image-input",
    "label": "Special 8 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial9Name": {
    "type": "text",
    "label": "Special 9 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial9": {
    "type": "image-input",
    "label": "Special 9 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial10Name": {
    "type": "text",
    "label": "Special 10 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial10": {
    "type": "image-input",
    "label": "Special 10 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  
  
  "pictureSpecial11Name": {
    "type": "text",
    "label": "Special 11 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial11": {
    "type": "image-input",
    "label": "Special 11 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },

  "pictureSpecial12Name": {
    "type": "text",
    "label": "Special 12 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial12": {
    "type": "image-input",
    "label": "Special 12 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },  
  "pictureSpecial13Name": {
    "type": "text",
    "label": "Special 13 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial13": {
    "type": "image-input",
    "label": "Special 13 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial14Name": {
    "type": "text",
    "label": "Special 14 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial14": {
    "type": "image-input",
    "label": "Special 14 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial15Name": {
    "type": "text",
    "label": "Special 15 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial15": {
    "type": "image-input",
    "label": "Special 15 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial16Name": {
    "type": "text",
    "label": "Special 16 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial16": {
    "type": "image-input",
    "label": "Special 16 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial17Name": {
    "type": "text",
    "label": "Special 17 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial17": {
    "type": "image-input",
    "label": "Special 17 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial18Name": {
    "type": "text",
    "label": "Special 18 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial18": {
    "type": "image-input",
    "label": "Special 18 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial19Name": {
    "type": "text",
    "label": "Special 19 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial19": {
    "type": "image-input",
    "label": "Special 19 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial20Name": {
    "type": "text",
    "label": "Special 20 name",
    "value": "",
    "group": "Custom Icon Upload Special"
  },
  "pictureSpecial20": {
    "type": "image-input",
    "label": "Special 20 picture",
    "value": "",
    "group": "Custom Icon Upload Special"
  },


  
  "backgroundColor": {
    "type": "colorpicker",
    "label": "Background color (use RGB/HSL)",
    "value": "rgb(255, 252, 228)",
    "group": "Color Settings"
  },
  "messageColor": {
    "type": "colorpicker",
    "label": "Message font color",
    "value": "rgba(0,0,0,1)",
    "group": "Color Settings"
  },
  "usernameBg": {
    "type": "colorpicker",
    "label": "Username background color",
    "value": "rgb(255, 66, 93)",
    "group": "Color Settings"
  },  
  "usernameColor": {
    "type": "colorpicker",
    "label": "Username font color",
    "value": "rgba(255,255,255,1)",
    "group": "Color Settings"
  },

  "moreColorBroadcaster": {
    "type": "checkbox",
    "label": "Use different color for broadcaster",
    "value": false,
    "group": "Broadcaster Color Settings"
  },  
  "broadcasterBackgroundColor": {
    "type": "colorpicker",
    "label": "Broadcaster Background color",
    "value": "rgb(255, 252, 228)",
    "group": "Broadcaster Color Settings"
  },
  "broadcasterMessageColor": {
    "type": "colorpicker",
    "label": "Broadcaster Message font color",
    "value": "rgba(0,0,0,1)",
    "group": "Broadcaster Color Settings"
  },
  "broadcasterUsernameBg": {
    "type": "colorpicker",
    "label": "Broadcaster Username background color",
    "value": "rgb(255, 66, 93)",
    "group": "Broadcaster Color Settings"
  },
  "broadcasterUsernameColor": {
    "type": "colorpicker",
    "label": "Broadcaster Username font color",
    "value": "rgba(255,255,255,1)",
    "group": "Broadcaster Color Settings"
  },

  "moreColorMod": {
    "type": "checkbox",
    "label": "Use different color for mods",
    "value": false,
    "group": "Mods Color Settings"
  },  
  "modBackgroundColor": {
    "type": "colorpicker",
    "label": "Mods Background color",
    "value": "rgb(255, 252, 228)",
    "group": "Mods Color Settings"
  },
  "modMessageColor": {
    "type": "colorpicker",
    "label": "Mods Message font color",
    "value": "rgba(0,0,0,1)",
    "group": "Mods Color Settings"
  },
  "modUsernameBg": {
    "type": "colorpicker",
    "label": "Mods Username background color",
    "value": "rgb(255, 66, 93)",
    "group": "Mods Color Settings"
  },
  "modUsernameColor": {
    "type": "colorpicker",
    "label": "Mods Username font color",
    "value": "rgba(255,255,255,1)",
    "group": "Mods Color Settings"
  },

  "moreColorVip": {
    "type": "checkbox",
    "label": "Use different color for VIPs",
    "value": false,
    "group": "VIPs Color Settings"
  },  
  "vipBackgroundColor": {
    "type": "colorpicker",
    "label": "VIPs Background color",
    "value": "rgb(255, 252, 228)",
    "group": "VIPs Color Settings"
  },
  "vipMessageColor": {
    "type": "colorpicker",
    "label": "VIPs Message font color",
    "value": "rgba(0,0,0,1)",
    "group": "VIPs Color Settings"
  },
  "vipUsernameBg": {
    "type": "colorpicker",
    "label": "VIPs Username background color",
    "value": "rgb(255, 66, 93)",
    "group": "VIPs Color Settings"
  },
  "vipUsernameColor": {
    "type": "colorpicker",
    "label": "VIPs Username font color",
    "value": "rgba(255,255,255,1)",
    "group": "VIPs Color Settings"
  },

  "moreColorArtist": {
    "type": "checkbox",
    "label": "Use different color for Artists",
    "value": false,
    "group": "Artists Color Settings"
  },  
  "artistBackgroundColor": {
    "type": "colorpicker",
    "label": "Artists Background color",
    "value": "rgb(255, 252, 228)",
    "group": "Artists Color Settings"
  },
  "artistMessageColor": {
    "type": "colorpicker",
    "label": "Artists Message font color",
    "value": "rgba(0,0,0,1)",
    "group": "Artists Color Settings"
  },
  "artistUsernameBg": {
    "type": "colorpicker",
    "label": "Artists Username background color",
    "value": "rgb(255, 66, 93)",
    "group": "Artists Color Settings"
  },
  "artistUsernameColor": {
    "type": "colorpicker",
    "label": "Artists Username font color",
    "value": "rgba(255,255,255,1)",
    "group": "Artists Color Settings"
  },


  "usernameFontLocal": {
    "type": "text",
    "label": "Username font local",
    "value": "",
    "group": "Typography"
  },
  "usernameFont": {
    "type": "googleFont",
    "label": "Username font Google",
    "value": "Rubik",
    "group": "Typography"
  },
  "usernameSize": {
    "type": "number",
    "label": "Username font size",
    "value": 16,
    "group": "Typography"
  },  
  "usernameWeight": {
    "type": "dropdown",
    "label": "Username font weight",
    "value": "600",
    "options": {
      "100": "100",
      "200": "200",
      "300": "300",
      "400": "400",
      "500": "500",
      "600": "600",
      "700": "700",
      "800": "800",
      "900": "900"
    },
    "group": "Typography"
  },
  "messageFontLocal": {
    "type": "text",
    "label": "Message font",
    "value": "",
    "group": "Typography"
  },
  "messageFont": {
    "type": "googleFont",
    "label": "Message font Google",
    "value": "Rubik",
    "group": "Typography"
  },
  "messageSize": {
    "type": "number",
    "label": "Message font size",
    "value": 16,
    "group": "Typography"
  },
  "messageWeight": {
    "type": "dropdown",
    "label": "Message font weight",
    "value": "600",
    "options": {
      "100": "100",
      "200": "200",
      "300": "300",
      "400": "400",
      "500": "500",
      "600": "600",
      "700": "700",
      "800": "800",
      "900": "900"
    },
    "group": "Typography"
  },
  "emoteSize": {
    "type": "number",
    "label": "Emote size",
    "value": 28,
    "group": "Typography"
  },
  "emoteOnlySize": {
    "type": "number",
    "label": "Emote only size",
    "value": 56,
    "group": "Typography"
  },
  "emoteQuality": {
    "type": "dropdown",
    "label": "Emote Quality",
    "value": 1,
    "options": {
      "1": "Normal",
      "2": "Good",
      "4": "Best"
    },
    "group": "Typography"
  },
  "alignMessages": {
    "label": "Align Messages",
    "type": "dropdown",
    "value": "flex",
    "options": {
      "flex": "Bottom",
      "block": "Top"
    },
    "group": "Typography"
  },
  "messagesLimit": {
    "type": "number",
    "label": "Messages limit",
    "value": 50,
    "group": "Settings"
  },
  "hideAfter": {
    "type": "number",
    "label": "Hide after seconds (999 to disable)",
    "value": 999,
    "group": "Settings"
  },
  "hideCommands": {
    "label": "Hide lines starting with ! (!command)",
    "type": "dropdown",
    "value": "no",
    "options": {
      "yes": "Yes",
      "no": "No"
    },
    "group": "Settings"
  },
  "ignoredUsers": {
    "label": "Ignored users (comma separated)",
    "type": "text",
    "value": "",
    "group": "Settings"
  },
  "botNames": {
    "label": "Bot names (comma separated)",
    "type": "text",
    "value": "StreamElements",
    "group": "Settings"
  },


  "cardMargin": {
    "type": "number",
    "label": "Card margin",
    "value": 12,
    "group": "Card Layout"
  },
  "cardRoundness": {
    "type": "slider",
    "label": "Card roundness",
    "value": 28,
    "min": 0,
    "max": 42,
    "steps": 1,
    "group": "Card Layout"
  },
  
  "cardIconSize": {
    "type": "slider",
    "label": "Icon size",
    "value": 32,
    "min": 0,
    "max": 96,
    "steps": 1,
    "group": "Card Layout"
  },  

  "cardIconRightMargin": {
    "type": "slider",
    "label": "Icon right margin",
    "value": 4,
    "min": -20,
    "max": 20,
    "steps": 1,
    "group": "Card Layout"
  },  

  "cardUsernameFontLocal": {
    "type": "text",
    "label": "Username font local",
    "value": "",
    "group": "Card Layout"
  },
  "cardUsernameFont": {
    "type": "googleFont",
    "label": "Username font (Google)",
    "value": "Rubik",
    "group": "Card Layout"
  },
  "cardUsernameSize": {
    "type": "number",
    "label": "Username font size",
    "value": 24,
    "group": "Card Layout"
  },  
  "cardUsernameWeight": {
    "type": "dropdown",
    "label": "Username font weight",
    "value": "600",
    "options": {
      "100": "100",
      "200": "200",
      "300": "300",
      "400": "400",
      "500": "500",
      "600": "600",
      "700": "700",
      "800": "800",
      "900": "900"
    },
    "group": "Card Layout"
  },

  
  "cardTitleFontLocal": {
    "type": "text",
    "label": "Title font local",
    "value": "",
    "group": "Card Layout"
  },
  "cardTitleFont": {
    "type": "googleFont",
    "label": "Title font (Google)",
    "value": "Rubik",
    "group": "Card Layout"
  },
  "cardTitleSize": {
    "type": "number",
    "label": "Title font size",
    "value": 16,
    "group": "Card Layout"
  },  
  "cardTitleWeight": {
    "type": "dropdown",
    "label": "Title font weight",
    "value": "600",
    "options": {
      "100": "100",
      "200": "200",
      "300": "300",
      "400": "400",
      "500": "500",
      "600": "600",
      "700": "700",
      "800": "800",
      "900": "900"
    },
    "group": "Card Layout"
  },



  "cardMessageFontLocal": {
    "type": "text",
    "label": "Message font local",
    "value": "",
    "group": "Card Layout"
  },
  "cardMessageFont": {
    "type": "googleFont",
    "label": "Message font (Google)",
    "value": "Rubik",
    "group": "Card Layout"
  },
  "cardMessageSize": {
    "type": "number",
    "label": "Message font size",
    "value": 16,
    "group": "Card Layout"
  },  
  "cardMessageWeight": {
    "type": "dropdown",
    "label": "Message font weight",
    "value": "600",
    "options": {
      "100": "100",
      "200": "200",
      "300": "300",
      "400": "400",
      "500": "500",
      "600": "600",
      "700": "700",
      "800": "800",
      "900": "900"
    },
    "group": "Card Layout"
  },




  "cardTipUse": {
    "type": "checkbox",
    "label": "Display tip cards",
    "value": true,
    "group": "Tip Card"
  },

  "cardTipTitleBgColor": {
    "type": "colorpicker",
    "label": "Card header background color",
    "value": "#03B198",
    "group": "Tip Card"
  },
  "cardTipBgColor": {
    "type": "colorpicker",
    "label": "Card message background color",
    "value": "#39DCB6",
    "group": "Tip Card"
  },
  "cardTipUsernameColor": {
    "type": "colorpicker",
    "label": "Card username color",
    "value": "rgb(255, 255, 255)",
    "group": "Tip Card"
  },
  "cardTipTitleTextColor": {
    "type": "colorpicker",
    "label": "Card title text color",
    "value": "rgb(255, 255, 255)",
    "group": "Tip Card"
  },
  "cardTipMessageColor": {
    "type": "colorpicker",
    "label": "Card message text color",
    "value": "rgb(255, 255, 255)",
    "group": "Tip Card"
  },
  
  "cardTipMinimum": {
    "type": "number",
    "label": "Minimum amount to show card (inclusive)",
    "value": 0,
    "group": "Tip Card Settings"
  },  
  "cardTipLabel1": {
    "type": "hidden",
    "label": "Title text",
    "group": "Tip Card Settings"
  },  
  "cardTipTitleText": {
    "type": "text",
    "label": "<amount> for donation amount, <currency> for $",
    "value": "Donated <currency><amount>!",
    "group": "Tip Card Settings"
  },  
  "cardTipIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/be9bd3f1-d846-4293-95b7-f54f8567753d.png",
    "group": "Tip Card Settings"
  },
     
  "cardSubUse": {
    "type": "checkbox",
    "label": "Display subscription cards",
    "value": true,
    "group": "Subscription Card"
  },
  

  "cardSubTitleBgColor": {
    "type": "colorpicker",
    "label": "Card header background color",
    "value": "#7449D6",
    "group": "Subscription Card"
  },
  "cardSubBgColor": {
    "type": "colorpicker",
    "label": "Card message background color",
    "value": "#837BE5",
    "group": "Subscription Card"
  },
  "cardSubUsernameColor": {
    "type": "colorpicker",
    "label": "Card username color",
    "value": "rgb(255, 255, 255)",
    "group": "Subscription Card"
  },
  "cardSubTitleTextColor": {
    "type": "colorpicker",
    "label": "Card title text color",
    "value": "rgb(255,255,255)",
    "group": "Subscription Card"
  },
  "cardSubMessageColor": {
    "type": "colorpicker",
    "label": "Card sub text color",
    "value": "rgb(255, 255, 255)",
    "group": "Subscription Card"
  },
  

  "cardSubNewLabel": {
    "type": "hidden",
    "label": "New subscriptions",
    "group": "Subscription Card (New sub)"
  },  
  "cardSubNewLabel1": {
    "type": "hidden",
    "label": "Title text",
    "group": "Subscription Card (New sub)"
  },  
  "cardSubNewTitleText": {
    "type": "text",
    "label": "",
    "value": "Just subscribed!",
    "group": "Subscription Card (New sub)"
  },    
  "cardSubNewIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/95d9c3fa-550c-4123-8678-5aa7e4910b35.png",
    "group": "Subscription Card (New sub)"
  },

  "cardResubLabel": {
    "type": "hidden",
    "label": "Resubscribe",
    "group": "Subscription Card (Resub)"
  },  
  "cardResubLabel1": {
    "type": "hidden",
    "label": "Title text",
    "group": "Subscription Card (Resub)"
  },  
  "cardResubTitleText": {
    "type": "text",
    "label": "<amount> months subscribed",
    "value": "Has resubscribed for <amount> months!",
    "group": "Subscription Card (Resub)"
  },  
  "cardResubIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/95d9c3fa-550c-4123-8678-5aa7e4910b35.png",
    "group": "Subscription Card (Resub)"
  },
  
  
  "cardGiftSubLabel": {
    "type": "hidden",
    "label": "Community Sub",
    "group": "Subscription Card (Community Sub)"
  },  
  "cardGiftSubLabel1": {
    "type": "hidden",
    "label": "Title text",
    "group": "Subscription Card (Community Sub)"
  },  
  "cardGiftSubTitleText": {
    "type": "text",
    "label": "<amount> subs given",
    "value": "Gifted <amount> subs!",
    "group": "Subscription Card (Community Sub)"
  },  
  "cardGiftSubIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/50154067-d6ec-4f40-b308-43e7c9f2b346.png",
    "group": "Subscription Card (Community Sub)"
  },
  
  
  "cardGiftSubTargetLabel": {
    "type": "hidden",
    "label": "Individual gift",
    "group": "Subscription Card (Target Gift)"
  },  
  "cardGiftSubTargetLabel1": {
    "type": "hidden",
    "label": "Title text",
    "group": "Subscription Card (Target Gift)"
  },  
  "cardGiftSubTargetTitleText": {
    "type": "text",
    "label": "<target> subs given",
    "value": "gifted <target> a sub!",
    "group": "Subscription Card (Target Gift)"
  },    
  "cardGiftSubTargetIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/50154067-d6ec-4f40-b308-43e7c9f2b346.png",
    "group": "Subscription Card (Target Gift)"
  },

  "cardCheerUse": {
    "type": "checkbox",
    "label": "Display cheer cards",
    "value": true,
    "group": "Cheer Card"
  },

  "cardCheerTitleBgColor": {
    "type": "colorpicker",
    "label": "Card header background color",
    "value": "#FA485C",
    "group": "Cheer Card"
  },
  "cardCheerBgColor": {
    "type": "colorpicker",
    "label": "Card background color",
    "value": "#FE8582",
    "group": "Cheer Card"
  },
  "cardCheerTitleTextColor": {
    "type": "colorpicker",
    "label": "Card title text color",
    "value": "rgb(255,255,255)",
    "group": "Cheer Card"
  },
  "cardCheerUsernameColor": {
    "type": "colorpicker",
    "label": "Card username color",
    "value": "rgb(255, 255, 255)",
    "group": "Cheer Card"
  },
  "cardCheerMessageColor": {
    "type": "colorpicker",
    "label": "Card message text color",
    "value": "rgb(255, 255, 255)",
    "group": "Cheer Card"
  },
  

  "cardCheerMinimum": {
    "type": "number",
    "label": "Minimum bits to show card (inclusive)",
    "value": 0,
    "group": "Cheer Card Settings"
  },  
  "cardCheerLabel1": {
    "type": "hidden",
    "label": "Header text",
    "group": "Cheer Card Settings"
  },  
  "cardCheerTitleText": {
    "type": "text",
    "label": "<amount> for bits number",
    "value": "Cheered x<amount> bits!",
    "group": "Cheer Card Settings"
  },  
  "cardCheerIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/835063d5-133a-4ee1-9867-ec3b60cfe98e.png",
    "group": "Cheer Card Settings"
  },

  "cardRaidUse": {
    "type": "checkbox",
    "label": "Display raid cards",
    "value": true,
    "group": "Raid Card"
  },

  "cardRaidTitleBgColor": {
    "type": "colorpicker",
    "label": "Card header background color",
    "value": "#1D78E5",
    "group": "Raid Card"
  },
  "cardRaidTitleTextColor": {
    "type": "colorpicker",
    "label": "Card title text color",
    "value": "rgb(255,255,255)",
    "group": "Raid Card"
  },
  "cardRaidUsernameColor": {
    "type": "colorpicker",
    "label": "Card username color",
    "value": "rgb(255, 255, 255)",
    "group": "Raid Card"
  },

  "cardRaidMinimum": {
    "type": "number",
    "label": "Minimum raiders to show card (inclusive)",
    "value": 0,
    "group": "Raid Card Settings"
  },  
  "cardRaidLabel1": {
    "type": "hidden",
    "label": "Header text",
    "group": "Raid Card Settings"
  },  
  "cardRaidTitleText": {
    "type": "text",
    "label": "<amount> for raiders number",
    "value": "Raided with <amount> viewers!",
    "group": "Raid Card Settings"
  },  
  "cardRaidIcon": {
    "type": "image-input",
    "label": "Icon image",
    "value": "https://cdn.streamelements.com/uploads/7577b328-c280-4285-a6c4-14cdf59cd3e0.png",
    "group": "Raid Card Settings"
  },




  "widgetName": {
    "type": "hidden",
    "value": "Comfy Chat"
  },
  "widgetAuthor": {
    "type": "hidden",
    "value": "Chroneco"
  },
  "widgetVersion": {
    "type": "hidden",
    "value": "1.1"
  },
  "widgetBaseAuthor": {
    "type": "hidden",
    "value": "lx"
  }

}

Data:
{"testMessage":"Test message","autoTest":false,"messageMargin":8,"bubbleRoundness":28,"badgeDisplay":"none","usernameRoundness":16,"usernamePosX":-8,"usernamePosY":-10,"usernameTilt":3,"useThonk":false,"bubbleTailSize":24,"bubbleTailDistance":24,"bubbleAnimationDuration":0.6,"positionBroadcaster":"left","positionMod":"left","positionViewer":"left","picDisplay":"subbadge","pictureSize":28,"picTilt":5,"pictureBroadcaster":"https://cdn.streamelements.com/uploads/eeb7275c-98b2-4e80-b674-a41a31784635.gif","pictureMod":"","pictureVip":"","pictureSub":"","pictureNonsub":"","pictureSpecial1Name":"","pictureSpecial1":"","pictureSpecial2Name":"","pictureSpecial2":"","pictureSpecial3Name":"","pictureSpecial3":"","pictureSpecial4Name":"","pictureSpecial4":"","pictureSpecial5Name":"","pictureSpecial5":"","pictureSpecial6Name":"","pictureSpecial6":"","pictureSpecial7Name":"","pictureSpecial7":"","pictureSpecial8Name":"","pictureSpecial8":"","pictureSpecial9Name":"","pictureSpecial9":"","pictureSpecial10Name":"","pictureSpecial10":"","pictureSpecial11Name":"","pictureSpecial11":"","pictureSpecial12Name":"","pictureSpecial12":"","pictureSpecial13Name":"","pictureSpecial13":"","pictureSpecial14Name":"","pictureSpecial14":"","pictureSpecial15Name":"","pictureSpecial15":"","pictureSpecial16Name":"","pictureSpecial16":"","pictureSpecial17Name":"","pictureSpecial17":"","pictureSpecial18Name":"","pictureSpecial18":"","pictureSpecial19Name":"","pictureSpecial19":"","pictureSpecial20Name":"","pictureSpecial20":"","backgroundColor":"rgba(255, 252, 228, 0.65)","messageColor":"rgba(0,0,0,1)","usernameBg":"rgb(255, 127, 65)","usernameColor":"rgba(255,255,255,1)","moreColorBroadcaster":true,"broadcasterBackgroundColor":"rgba(255, 252, 228, 0.65)","broadcasterMessageColor":"rgba(0,0,0,1)","broadcasterUsernameBg":"rgb(99, 65, 255)","broadcasterUsernameColor":"rgba(255,255,255,1)","moreColorMod":true,"modBackgroundColor":"rgba(255, 252, 228, 0.65)","modMessageColor":"rgba(0,0,0,1)","modUsernameBg":"rgb(27, 180, 71)","modUsernameColor":"rgba(255,255,255,1)","moreColorVip":true,"vipBackgroundColor":"rgba(255, 252, 228, 0.65)","vipMessageColor":"rgba(0,0,0,1)","vipUsernameBg":"rgb(255, 66, 93)","vipUsernameColor":"rgba(255,255,255,1)","usernameFont":"Rubik","usernameSize":16,"usernameWeight":"600","messageFont":"Rubik","messageSize":16,"messageWeight":"600","emoteSize":28,"emoteOnlySize":56,"alignMessages":"flex","messagesLimit":50,"hideAfter":999,"hideCommands":"yes","ignoredUsers":"Nightbot","botNames":"StreamElements, Nightbot","widgetName":"Comfy Chat","widgetAuthor":"Chroneco","widgetVersion":"1.0","widgetBaseAuthor":"lx","testLabel1":"Turn it on each of the settings","testTipEvent":"Test Tip","testNewSubEvent":"Test New Subscriber","testResubEvent":"Test Resubscriber","testGiftSubEvent":"Test Gift Sub Community","testGiftSubTargetEvent":"Test Gift Sub Target","testCheerEvent":"Test Cheer Bits","testRaidEvent":"Test Raid","autoTestEvents":false,"bubbleAnimationName":"bubblePop","pictureArtist":"","moreColorArtist":false,"artistBackgroundColor":"rgb(255, 252, 228)","artistMessageColor":"rgba(0,0,0,1)","artistUsernameBg":"rgb(255, 66, 93)","artistUsernameColor":"rgba(255,255,255,1)","usernameFontLocal":"","messageFontLocal":"","emoteQuality":1,"cardMargin":12,"cardRoundness":28,"cardIconSize":32,"cardIconRightMargin":4,"cardUsernameFontLocal":"","cardUsernameFont":"Rubik","cardUsernameSize":24,"cardUsernameWeight":"600","cardTitleFontLocal":"","cardTitleFont":"Rubik","cardTitleSize":16,"cardTitleWeight":"600","cardMessageFontLocal":"","cardMessageFont":"Rubik","cardMessageSize":16,"cardMessageWeight":"600","cardTipUse":true,"cardTipTitleBgColor":"#03B198","cardTipBgColor":"#39DCB6","cardTipUsernameColor":"rgb(255, 255, 255)","cardTipTitleTextColor":"rgb(255, 255, 255)","cardTipMessageColor":"rgb(255, 255, 255)","cardTipMinimum":0,"cardTipTitleText":"Donated <currency><amount>!","cardTipIcon":"https://cdn.streamelements.com/uploads/be9bd3f1-d846-4293-95b7-f54f8567753d.png","cardSubUse":true,"cardSubTitleBgColor":"#7449D6","cardSubBgColor":"#837BE5","cardSubUsernameColor":"rgb(255, 255, 255)","cardSubTitleTextColor":"rgb(255,255,255)","cardSubMessageColor":"rgb(255, 255, 255)","cardSubNewTitleText":"Just subscribed!","cardSubNewIcon":"https://cdn.streamelements.com/uploads/95d9c3fa-550c-4123-8678-5aa7e4910b35.png","cardResubTitleText":"Has resubscribed for <amount> months!","cardResubIcon":"https://cdn.streamelements.com/uploads/95d9c3fa-550c-4123-8678-5aa7e4910b35.png","cardGiftSubTitleText":"Gifted <amount> subs!","cardGiftSubIcon":"https://cdn.streamelements.com/uploads/50154067-d6ec-4f40-b308-43e7c9f2b346.png","cardGiftSubTargetTitleText":"gifted <target> a sub!","cardGiftSubTargetIcon":"https://cdn.streamelements.com/uploads/50154067-d6ec-4f40-b308-43e7c9f2b346.png","cardCheerUse":true,"cardCheerTitleBgColor":"#FA485C","cardCheerBgColor":"#FE8582","cardCheerTitleTextColor":"rgb(255,255,255)","cardCheerUsernameColor":"rgb(255, 255, 255)","cardCheerMessageColor":"rgb(255, 255, 255)","cardCheerMinimum":0,"cardCheerTitleText":"Cheered x<amount> bits!","cardCheerIcon":"https://cdn.streamelements.com/uploads/835063d5-133a-4ee1-9867-ec3b60cfe98e.png","cardRaidUse":true,"cardRaidTitleBgColor":"#1D78E5","cardRaidTitleTextColor":"rgb(255,255,255)","cardRaidUsernameColor":"rgb(255, 255, 255)","cardRaidMinimum":0,"cardRaidTitleText":"Raided with <amount> viewers!","cardRaidIcon":"https://cdn.streamelements.com/uploads/7577b328-c280-4285-a6c4-14cdf59cd3e0.png"}