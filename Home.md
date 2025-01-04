# Welcome to the iframe+ wiki!

## Description:
iframe+ by kilgorezer is a TurboWarp extension that adds functionality to the iframe extension, targeted towards advanced users.

## Blocks:
**When message received:** A hat block that runs when a message is sent from the iframe using window.parent.postMessage.\
**Send message ():** A stack block that sends a message to the iframe that can be received with the onmessage event.\
**iframe message:** A reporter block that gets the last received message. Defaults to an empty string.\
\
**iframe element:** A reporter block that gets the iframe element, or an empty iframe if there is no iframe element. There is no way to directly use this without another extension.\
**Stylize iframe using CSS ():** Overrides stylesheet. Use the px unit to set the position/width relative to the grid.\
**Enable iframe transparency:** Forces the background to be white.\
**Disable iframe transparency:** Forces the background to be transparent.\
**iframe+ version:** Current version of iframe+

## Usage:
Copy this code into the text section on load custom extension:\
`(function (Scratch) {
  "use strict";
  // This is a loader that automatically loads the extension from GitHub.
  Scratch.extensions.unsandboxed = true
  Scratch.fetch(
    "https://raw.githubusercontent.com/kilgorezer/turbowarpIframeplus/main/iframeplus.js",
  )
    .then(function (response) {
      return response.text();
    })
    .then(function (data) {
      new Scratch.constructor.constructor(data)(); // Bypasses sandboxed mode.
    });
})(Scratch);
`