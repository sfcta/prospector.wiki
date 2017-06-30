&laquo; Back to [[Recipes for typical tasks]]

---

You need to do two things to add a new data visualization tool to the Prospector website:

1. Make a copy of one of the existing folders as a starting point; I'd suggest copying `CMP` since it is simpler than the TNC tool. Rename it to something simple, e.g. `mytool`
2. Edit `prospector/webpack.config.js` and add the name of your folder to the `sfcta_components` array at the top of the file:
```js
const sfcta_components = [
     'cmp',
     'tnc',
     'mytool',
];
```

That's it! When you rebuild prospector and view the site locally, there will be a new thumbnail which runs your code.
