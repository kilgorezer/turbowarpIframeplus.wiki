# Welcome to the iframe+ wiki!

## Description:
iframe+ by kilgorezer is a TurboWarp extension that adds functionality to the iframe extension, targeted towards advanced users.

## Installation:
Copy this code into the text section on load custom extension:\
`(function(Scratch){Scratch.fetch("https://raw.githubusercontent.com/kilgorezer/turbowarpIframeplus/main/iframeplus.js").then((r)=>r.text()).then((d)=>{eval(d)})})(Scratch);`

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