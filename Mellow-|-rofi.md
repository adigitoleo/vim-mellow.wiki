An experimental rofi theme to match the light Mellow theme.

```
/* Mellow light theme for rofi: general app/file picker layout. */

/* ==================== Container element styles. ==================== */

* {
    /* Default variables, can be overriden in individual elements. */

    font: "Liberation Mono 18";
    background-color: #F2DDBC;
    text-color: #0F0908;
    border-color: #8A4B53;
    highlight: bold underline #AF0032;

    /* Custom variables, need to be referenced via @variable-name. */

    text-color-selected-active: #BF472C;
    background-color-selected: #F5BB89;
    background-color-selected-urgent: #FF7477;

    text-color-unselected: #8A7B85;
    text-color-unselected-active: #D47D49;
    text-color-unselected-urgent: #FF7477;
    background-color-unselected-alternate: #E0CCAE;
}


#window {
    /* May contain 'overlay' and 'mainbox'. */
    border: 0.2em;
    anchor: north;
    location: north;
    y-offset: 15%;
}

#mainbox {
    /* May contain 'inputbar', 'listview', 'mode-switcher' and 'message' */
    children: [mode-switcher, inputbar, message, listview];
}


#inputbar {
    /* May contain 'box', 'case-indicator', 'prompt', 'entry', 'num-rows', and */
    /* 'num-filtered-rows'. */
    children: [entry, case-indicator];
    margin: 0.3em 1.7em;

}

#listview {
    /* May contain 'scrollbar' and 'element'. */
    /* Disable scrollbar by setting #scrollbar{ enabled: false; } */
    fixed-height: false;
    dynamic: true;
    scrollbar: true;
    spacing: 0;
    padding: 0 0.2em 0.2em;
}

#mode-switcher {
    /* Contains 'button'. */
    padding: 0 1.8em;
}

#message {
    /* Contains 'textbox'. */
    padding: 0.2em;
}


/* ==================== Child element styles. ==================== */

#case-indicator {
    padding: 0 0.2em;
    text-color: @text-color-unselected-urgent;
}

#entry {
    padding: 0.2em;
}

#scrollbar {
   handle-color: @border-color;
   handle-width: 0.4em;
   padding: 0 0 0 0.2em;
}

#element {
    padding: 0.2em;
}

#element-icon {
    size: 1.2em;
}

#element-text{
    padding: 0 0 0 0.2em;
}

#button {
    padding: 0.2em;
    text-color: @text-color-unselected-active;
    border: 0 0 0.2em 0;
    border-color: @background-color;
}

#textbox {
    padding: 0.2em;
}


/* ==================== Element state styles. ==================== */

#button selected {
    text-color: @text-color-selected-active;
    background-color: @background-color-unselected-alternate;
    border-color: @border-color;
}

#element normal.normal {
    text-color: @text-color-unselected;
}

#element normal.active {
    text-color: @text-color-unselected-active;
}

#element normal.urgent {
    text-color: @text-color-unselected-urgent;
}

#element selected {
    background-color: @background-color-selected;
}

#element selected.normal {
    text-color: @text-color-selected;
}

#element selected.active {
    text-color: @text-color-selected-active;
}

#element selected.urgent {
    background-color: @background-color-selected-urgent;
}

#element alternate {
    background-color: @background-color-unselected-alternate;
}

#element alternate.normal {
    text-color: @text-color-unselected;
}

#element alternate.normal.active {
    text-color: @text-color-unselected-active;
}

#element alternate.urgent {
    text-color: @text-color-unselected-urgent;
}
```