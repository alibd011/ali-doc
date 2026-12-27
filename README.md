# Ali Doc
**Create. Edit. Download.**

Ali Doc is a browser-based, desktop-first PDF form-filling website. It is not an Android or installable desktop app. It is designed to run in modern browsers (Chrome, Edge and Firefox), with a responsive mobile layout.

## Current prototype
- Login and Create Account screens (local browser-only demo accounts).
- Admin upload workflow for PDF templates.
- One-time field mapping by dragging on the PDF preview.
- Move, resize, rename, change type, and delete mapped fields.
- Text, Number, Date, Dropdown, Checkbox and Random Value field types.
- Publish templates to the user template gallery.
- Fill fields and export a completed PDF or current page as PNG.
- Multi-page PDF navigation and zoom controls.
- Original template and field layout are kept separate from form entries.

## Run locally
Open `index.html` in a modern browser. For best PDF.js compatibility, use a simple local web server (for example VS Code Live Server).

## Demo admin
The prototype treats **admin@alidoc.local** as the demo admin email. Create an account using that email to access the Admin Panel. This is only a local prototype convention, not secure authorization. Do not use real passwords or sensitive documents in this prototype.

## Deployment and future domain
This repository is structured as a static website and can be deployed to Vercel, Netlify or GitHub Pages. A custom domain can be connected later in the hosting provider's domain settings; the website does not need to be rewritten for that.

## Important security and cloud notes
Authentication and storage are currently browser-local prototype features. They are not production security. Before public launch, connect a real authentication provider (such as Firebase Auth), server-enforced admin roles, and cloud storage/database for original PDFs and published template mappings. Never store user-entered form values in shared template records. Add file size/type validation, access rules, and server-side authorization before accepting real documents.
