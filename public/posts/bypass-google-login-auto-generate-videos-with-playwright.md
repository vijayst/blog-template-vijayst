---
slug: bypass-google-login-auto-generate-videos-with-playwright
title: Bypass Google Login & Auto-Generate Videos with Playwright
description: Learn to bypass Google Auth using Playwright cookies and automate high-quality screencast videos for launches and demos in minutes.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-06-23T18:15:47.319Z
updatedTime: 2026-06-23T18:15:47.319Z
chatId: e736d0ff-55ca-432d-a5e4-410ea48106e6
redirects:
  - e736d0ff-55ca-432d-a5e4-410ea48106e6
---
Automating test flows that involve third-party authentication, like "Sign in with Google," is a notorious pain point. You’ve likely encountered the "This browser or app may not be secure" warning or endless CAPTCHA loops that cause your CI pipeline to fail.

Furthermore, modern development teams aren't just responsible for testing; they are increasingly asked to generate marketing assets, such as "Launch Day" videos for sites like Product Hunt.

In this guide, we’ll look at how to bypass flaky Google logins using Playwright and how to repurpose that automation logic to generate high-quality screencast videos automatically.

### Bypassing "Sign in with Google" with Cookie Auth

The most robust way to handle Google Authentication in an automated environment is not to type credentials into the login form. Instead, you should simulate an already-logged-in state by injecting pre-saved cookies.

This approach is faster, more reliable, and avoids bot detection entirely.

**The Process:**
1.  Log in to your application manually once using your standard Chrome browser.
2.  Use the Playwright command to export your session state (cookies) to a file named `auth.json`.
    ```bash
    npx playwright codegen --save-storage=auth.json
    ```
3.  Update your automation script to load this state before navigating to your app.

**The Code:**
```javascript
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext({
    // Load your pre-saved login cookies
    storageState: 'auth.json' 
  });
  const page = await context.newPage();

  // You are now logged in without seeing the Google sign-in screen
  await page.goto('https://your-app.com/dashboard');
  
  // ... continue with your test ...
  await browser.close();
})();
```

### Automating "Launch Video" Generation

Once you have authenticated, you can leverage Playwright’s recording capabilities to generate videos. This is useful for creating visual records of test executions or, as we will discuss next, for creating marketing demos.

Playwright allows you to record browser activity to a video file by passing simple configuration options to the `browser.newContext` method.

```javascript
const context = await browser.newContext({
  storageState: 'auth.json', // Re-use your login bypass
  recordVideo: {
    dir: 'videos/',          // Output folder
    size: { width: 1280, height: 720 } // Resolution
  }
});
```

**Crucial Note:** Videos are buffered in memory during the run. They are only saved to disk and finalized when `context.close()` is called.

### Writing Scripts with English Prompts

Playwright is code-first, but you don't have to write every line manually. Large Language Models (LLMs) are excellent at translating English descriptions into Playwright code, especially when you provide a structured template.

**To get the code you need, use a prompt like this:**

> "Write a Playwright script using JavaScript.
> 1. Launch a new browser context.
> 2. Load cookies from 'auth.json' to bypass login.
> 3. Turn on video recording and save to 'videos/'.
> 4. Navigate to [Your URL] and wait for the element with class '.success-state' to appear.
> 5. Close the context to save the video."

### Use Case: Recording Product Hunt Tours (The External Site Challenge)

A common request for a launch day is to have a video showing your product on a platform like Product Hunt. Since you don't own Product Hunt, you can't control their UI, but you can write a script to "tour" the page.

**Warning:** Never use automation to interact with buttons (like upvoting) on external platforms, as this violates terms of service and triggers bot detectors. Use these scripts only for "Read-Only" screencasting.

**The Strategy:**
To make a video look professional, automated scrolling needs to be smooth. Standard browser scrolling happens instantly, which looks bad on video. You need to chunk the scroll operation into small steps with delays.

**The "Smooth Scroll" Script:**

```javascript
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch({ headless: false });
  
  // Enable Video Recording
  const context = await browser.newContext({
    recordVideo: {
      dir: 'launch-videos/',
      size: { width: 1920, height: 1080 } // 1080p for social media
    }
  });

  const page = await context.newPage();

  // Navigate to the external launch page
  await page.goto('https://www.producthunt.com/posts/your-product');
  await page.waitForLoadState('networkidle'); // Wait for images to load

  console.log("Recording tour...");

  // Smooth Scroll Logic
  const scrollHeight = await page.evaluate(() => document.body.scrollHeight);
  const viewportHeight = 1080;
  const totalScrollDistance = scrollHeight - viewportHeight;
  const steps = 50; // Number of movements
  const delay = 200; // Time between movements (total time approx 10s)

  for (let i = 0; i <= steps; i++) {
    const distance = (totalScrollDistance / steps) * i;
    
    // Scroll incrementally
    await page.evaluate((val) => window.scrollTo(0, val), distance);
    
    // Random small mouse movement to make it look human
    await page.mouse.move(800 + Math.random() * 100, 500 + Math.random() * 100);
    
    // Wait to render the frame
    await page.waitForTimeout(delay);
  }

  // Finalize video
  await context.close();
  await browser.close();
})();
```

### Summary

By combining **Cookie Authentication**, **Video Recording**, and **Smooth Scrolling**, you can turn Playwright into a powerful tool not just for testing, but for automating the creation of launch day assets. You ensure your tests are reliable by bypassing the login screen, and you save your marketing team hours of manual recording work.