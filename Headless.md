# Render using headless browsers

So one if most common scenarious (which appears to even used by Google) is queue pages and render using optimized headless browsers.

In this project I wrote two renderers for that:

1. Basic puppeteer:

the code is really simple just opens a page and wait untill its loaded then return page DOM.

```js
async function render(url) {
  const start = Date.now();

  const browser = await puppeteer.connect({ browserWSEndpoint });
  const page = await browser.newPage();

  try {
    await page.goto(url, { waitUntil: 'networkidle0' });
    const renderTime = Date.now() - start;
    const screenshot = await page.screenshot({ encoding: 'base64' });
    const html = await page.content();
    await page.close();
    return { html, renderTime, screenshot };
  } catch (error) {
    await page.close();
    return { error: error.message };
  }
}
```


2. Optimized pueppeteer:

same method as above with some optimizations.

The optimizations done to this method are:
1. Intercept the requests and abort anything besides: `'document', 'script', 'xhr', 'fetch'`.
2. HTML caching: but I removed it because its better to manage duplicate pages in queueing phase.
3. TOOD: manipulate the html/js to run faster (if posible)
4. DNS caching which I think browser handles it (just to mention)


```js
async function render(url) {
  const start = Date.now();

  const browser = await puppeteer.connect({ browserWSEndpoint });
  const page = await browser.newPage();
  await page.setViewport({ width: 1920, height: 1080 });

  // Optimizations
  await page.setRequestInterception(true);

  page.on('request', (req) => {
    // 2. Ignore requests for resources that don't produce DOM
    const allowlist = ['document', 'script', 'xhr', 'fetch'];
    if (!allowlist.includes(req.resourceType())) {
      return req.abort();
    }

    // 3. Pass through all other requests.
    return req.continue();
  });

  try {
    await page.goto(url, { waitUntil: 'load' });
    const renderTime = Date.now() - start;
    const screenshot = await page.screenshot({ encoding: 'base64' });
    const html = await page.content();
    await page.close();
    return { renderTime, html, screenshot };
  } catch (error) {
    await page.close();
    return { error: error.message };
  }
}
```

## TODOs?
I think (and as many other people did in their projects) this method is optmized as it is.

So to improve performance probably the best method seems to be run it in clustrered environment with some launch options to reduce resource usage. Docker and containers can be a good environment to do that.
