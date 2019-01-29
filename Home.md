Usage
====

Start by creating a new Tuna object like so:

```javascript
var context = new AudioContext();
var tuna = new Tuna(context);
```

You need to pass the audio context you're using in your application. Tuna will be using it to create its effects.

You create a new tuna node as such:

```javascript
var chorus = new tuna.Chorus({
    rate: 1.5,
    feedback: 0.2,
    delay: 0.0045,
    bypass: 0
});
```
You can then connect the tuna node to native Web Audio just as you would normally:

```javascript
var input = context.createGain();
var output = context.createGain();
input.connect(chorus);
chorus.connect(output);
```

Tuna nodes masquerades as a normal web audio nodes, so you can
seamlessly connect with AudioNodes created by the AudioContext.