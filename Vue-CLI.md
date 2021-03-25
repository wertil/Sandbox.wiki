package.json: ``vue cli-service build --modern``

``--modern`` outputs 2 bundles: legacy (not ES6), modern (ES6,  potentially reduce your application’s build size by 16%),

if browser detects ES6 it will use modern bundle, otherwise uses legcy bundle


# locally test build
install local server ``npm i -D http-server``  (-D shorthand for --save-dev)

add this script to package.json: ``"start": "http-server dist``