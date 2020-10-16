# Welcome to the model-viewer-add-annotations-on-click wiki!

This is a explanation on how to add the functionality to add annotations to the model viewer on click. Like the [[example|https://sietsenefs.github.io/model-viewer-add-annotations-on-click/index.html]] I made. <br> 
It can be useful if you want users to have an interactive experience with the 3d model and combined with php can even be used to let user give feedback trough annotations.

## Installing model viewer

First you will need to install the model viewer itself onto your website which is pretty easy and a simple guide can be found [[here|https://codelabs.developers.google.com/codelabs/model-viewer/index.html?index=..%2F..index#0]] and some more info can be found [[here|https://modelviewer.dev/]]

## Adding interactive annotations

Although you can add annotations dynamically in model viewer like they do [[here|https://modelviewer.dev/examples/annotations.html]] there is currently no straight forward way to add annotations while viewing the model viewer in the browser.
This is why I made this GitHub to make it easier to add this functionality yourself.

* First you will need to add `ondblclick="onClick()"` to your model viewer element here I used double click but I will also work with a normal onclick.
* Then add a function that gets the position and normal on the model from your cursor with the `positionAndNormalFromPoint(pixelX, pixelY)` method (see explanation what this [[does|https://modelviewer.dev/]]) and add a new hotspot with that position and normal.
It should look something like this:
`<script>`
    `var hotspotCounter = 3;`
    `function addHotspot(MouseEvent) {`
       
`const viewer = document.querySelector('#modelblock');`
`const rect = viewer.getBoundingClientRect();`

`const x = event.clientX - rect.left;`
`const y = event.clientY - rect.top;`
`const positionAndNormal = viewer.positionAndNormalFromPoint(x, y);`


`if (positionAndNormal == null) {`
`console.log('no hit result: mouse = ', x, ', ', y);`
`return;`
`}`
`const {position, normal} = positionAndNormal;`

`const hotspot = document.createElement('button');`
`hotspot.slot = `hotspot-${hotspotCounter ++}`;`

`hotspot.classList.add('hotspot');`
`hotspot.classList.add('selected');`
`hotspot.id = `hotspot-${hotspotCounter}`;`
`hotspot.dataset.position = position.toString();`
`if (normal != null) {`
`hotspot.dataset.normal = normal.toString();`

`}`
`viewer.appendChild(hotspot);`
`console.log('mouse = ', x, ', ', y, positionAndNormal);`
`}`
`</script>`

