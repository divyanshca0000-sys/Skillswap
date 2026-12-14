# SkillSwap

A static, responsive student skill-sharing landing page. It uses plain HTML and CSS and does not require a server, build step, or visitor sign-in.

## Deploy to Netlify

1. Sign in to Netlify and choose **Add new site → Deploy manually**.
2. Drag the contents of this project folder into the deploy area, or connect the project repository.
3. For a repository deploy, use the project folder as the base and publish directory. No build command is needed.
4. Open the public `netlify.app` URL Netlify provides. In site settings, confirm visitor access is public and password protection is off.

The included `netlify.toml` sets the publish directory to the project root.

## Deploy to Vercel

1. Push this project folder to a Git repository and import it in Vercel.
2. Choose **Other** as the framework preset. Leave the build command blank and set the output directory to `.` (the project root).
3. Deploy, then open the public `vercel.app` URL. Ensure deployment protection is disabled for public visitors.

## Project files

- `index.html` — landing page and section navigation
- `css/style.css` — responsive page styling
- `js/` — empty starter files reserved for future interactions

All page navigation uses in-page anchors, and the stylesheet uses a relative path. The optional Google Fonts import has local system-font fallbacks.
