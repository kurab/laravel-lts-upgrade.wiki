## fail to "npm run dev"
After upgrade from 5.5 to 6.x, you might fail to exec "npm run dev".
-> re-install node_modules

```
$ rm -rf node_modules
$ rm package-lock.json
$ npm install
$ npm run dev
```