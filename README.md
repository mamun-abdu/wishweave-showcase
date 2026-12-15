# WishWeave — Idea to Build Canvas

WishWeave is a small browser app that turns a rough idea into a simple build plan. I made it after using a community wishlist, where a good idea can look new just because related ideas are hard to find. It comes from my AWS Builder Center Wishlist idea, "Show Related Wishes Before I Post."

**Live demo:** https://mamun-abdu.github.io/wishweave-showcase/

## What it does

- Lets you write a rough idea without polishing it first.
- Turns the idea into a small build canvas: problem, audience, possible solution, and next step.
- Suggests a few tags from the text.
- Compares the idea with a small demo library and shows related concepts.
- Lets you copy the build canvas or save drafts in the browser.

The matching is simple on purpose, so you can see how it works. It doesn't use an account or any external API, and nothing is sent anywhere.

## Run it locally

No build step is needed. Open `index.html` in a browser.

## Deploying on AWS Amplify Hosting

WishWeave is a static site, so it can be hosted with AWS Amplify Hosting:

1. Open the AWS Amplify console and choose **New app → Host web app → GitHub**.
2. Authorize the AWS Amplify GitHub App and select this repository.
3. Keep the default build settings for a static site, then choose **Save and deploy**.
4. Open the generated `amplifyapp.com` URL and test the app.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `ARTICLE_OUTLINE.md`: outline for a write-up about the project
- `LICENSE`: MIT

## Notes

This is an independent community project and is not an AWS product.
