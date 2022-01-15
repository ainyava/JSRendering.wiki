# Render inside NodeJS environment
One of the fastest and reasonable methods is just simulate a simple DOM and run the JS code inside NodeJS environment.

* [assaf/zombie](https://github.com/assaf/zombie)
* [jsdom/jsdom](https://github.com/jsdom/jsdom).

1. ZombieJS
One solution to do that is using ZombieJS library which implemented jsdom and some other stuff to test javascript applications inside node.js envionment.

Using zombie I wrote this renderer: (simple and fast)
```js
const request = (url) =>
  new Promise((resolve, reject) => {
    browser.visit(encodeURI(url), () => {
      if (browser.error) {
        reject(browser.error);
      }
      resolve(browser.source);
    });
  });

async function render(url) {
  try {
    const start = Date.now();
    const html = await request(url);
    const renderTime = Date.now() - start;
    return { html, renderTime };
  } catch (error) {
    return { error };
  }
}
```

2. Axios/JSDOM
another solution is going deeper and implement this via axios for request webpage and jsdom to render.

again fast and simple:
```js
async function render(url) {
  try {
    const start = Date.now();
    const req = await axios.get(encodeURI(url));
    const dom = new JSDOM(req.data, { runScripts: 'dangerously' });
    const html = dom.window.document.documentElement.outerHTML;
    const renderTime = Date.now() - start;
    return { html, renderTime };
  } catch (error) {
    return { error };
  }
}
```

## TODOs?
There are posible ideas to optimize these methods to render faster like manipulate the HTML/JS code to run faster which for now is theory and not sure posible.
