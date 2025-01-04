# Welcome to the iframe+ wiki!

## Description:
iframe+ by kilgorezer is a TurboWarp extension that adds functionality to the iframe extension, targeted towards advanced users.

## Load Extension:
https://turbowarp.org/editor?extension=data:text/javascript%2CScratch.fetch%28%22https://raw.githubusercontent.com/kilgorezer/turbowarpIframeplus/main/iframeplus.js%22%29.then%28%28r%29%3D%3Er.text%28%29%29.then%28%28d%29%3D%3E%7Beval%28d%29%7D%29 \
Or, if you are in TurboWarp, load it from this URI:\
`data:text/javascript%2CScratch.fetch%28%22https://raw.githubusercontent.com/kilgorezer/turbowarpIframeplus/main/iframeplus.js%22%29.then%28%28r%29%3D%3Er.text%28%29%29.then%28%28d%29%3D%3E%7Beval%28d%29%7D%29`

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