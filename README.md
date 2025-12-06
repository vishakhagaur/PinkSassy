# Blog Website (full project)

## What's included
- Node.js + Express backend (server.js)
- SQLite database (created automatically)
- Public site (HTML/CSS/JS) styled with pink + cream theme
- Admin panel (admin/admin.html) to add posts and view total visitors
- Search, categories, responsive layout

## Quick start
1. Unzip project.
2. In project folder, run:
   ```
   npm install
   npm start
   ```
3. Open http://localhost:3000 in your browser.
4. Admin panel: http://localhost:3000/admin/
   - Default admin password: **admin123** (change this immediately)

## Notes
- Posts are stored in `database.sqlite` (created automatically).
- The view counter increments when visitors load the home or a post page.
- To change the site title or colors, edit `public/style.css` and `public/index.html`.
