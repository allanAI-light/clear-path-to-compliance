# Clear Path to Compliance

The Systems Plus "A Clear Course to Compliance" landing page, a single static page built with plain HTML, CSS and JavaScript.

## Where the site lives

The site files are in the subfolder:

`Systems Plus_ A Clear Course/`

- `index.html`: the whole page, including its styles and animations.
- `support.js`: shared helper script.
- `assets/`: the Systems Plus logo.
- `vendor/`: the React library files the page uses.

This folder is the Netlify **publish directory**. Don't move the files out of it without updating the Netlify settings.

## How it's published

- The repository is connected to Netlify, which deploys the `main` branch automatically on every push.
- The live site is at https://a-clear-course.netlify.app. Netlify's team protection may ask visitors to sign in, so check the project's settings in Netlify if the site doesn't open for everyone.

## Preview locally

Open `Systems Plus_ A Clear Course/index.html` in your browser. No build step is needed.

## Motion setting

The "Why Systems Plus?" section flips its three numbers when it scrolls into view. Visitors who have **reduced motion** turned on see the final numbers straight away, with no flip. This is intentional for accessibility. To see the flip, turn the setting off:

- **Windows:** Settings → Accessibility → Visual effects → Animation effects.

## Notes

- Keep the site's content in `index.html`, and make one small change at a time.
- Commit and push when you want a change live.
