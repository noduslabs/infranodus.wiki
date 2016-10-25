To install node lemmer you might need to download it from https://github.com/grachev/node-lemmer, copy the files inside node-lemmer-master to node_modeles/node-lemmer folder (overwrite), and then run `npm install node-lemmer` in node_modules.


LiveChat (or any other stats/javascript) install so it shows only on big screens - add to `views/statsbelow.ejs`

```javascript
          <script type="text/javascript">
if (matchMedia('only screen and (min-width: 900px)').matches) {
           // Code here
}
        </script>
```