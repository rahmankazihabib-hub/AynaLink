# Ayma Link

A creator workspace that turns a keyword comment into a private resource reply. Built with Next.js App Router, PostgreSQL, and Drizzle ORM.

## Start using the workspace

1. Select **Create automation**. Give the rule a name, a trigger keyword, and a private reply. Optionally add a resource URL and button label.
2. Use the rule’s three-dot menu and select **Test keyword** to try it. Keywords match whole words and phrases without case sensitivity.
3. Open **Blogger setup**. Save your blog URL and copy your workspace’s embed code.
4. In Blogger, open **Layout → Add a Gadget → HTML/JavaScript**. Paste the snippet into **Content**, save the gadget, and save your layout.
5. Visit the blog to load the widget. Readers enter their keyword in the widget and receive the matching private reply immediately.

You can also share the standalone widget URL without installing anything on a blog. Each public widget includes only its workspace’s active rules. Pausing a rule stops new replies without removing past delivery history.

## Delivery and privacy

Messages are delivered inside Ayma Link’s private reader inbox, not to Instagram, Messenger, or email. The widget has its own comment field and does not intercept native Blogger comments. A reader’s conversation is retained in their current browser tab when session storage is available.

The dashboard needs no signup. A random, HTTP-only cookie identifies the owner; only a hash of the owner key is stored in PostgreSQL. The public widget ID does not grant dashboard access. Keep the browser cookie to retain access to the workspace.

New workspaces include working sample resources and clearly labeled example analytics. **Settings → Remove example data** clears the examples while preserving custom rules, edited templates, and actual deliveries.

## Development

- Use Node.js and a PostgreSQL database.
- Set `DATABASE_URL` in `.env` and configure the database target in `drizzle.config.json` when using a different local database.
- Install dependencies with `npm install`.
- Apply the tables with `npx drizzle-kit push`.
- Run the development application with `npm run dev`.
- Validate using `npx next typegen`, `npm exec tsc -- --noEmit --pretty false`, and `npm run build`.

The health endpoint is `/api/health`. Production deployment uses the platform-managed build and start process. Serve the application over HTTPS when embedding it on an HTTPS Blogger site.

## Included features

- Isolated, persistent workspaces and configurable creator profiles
- Keyword rule creation, editing, testing, pausing, resuming, and deletion
- Working starter resources and cover artwork
- Date-filtered metrics and searchable automation lists
- Delivery details, source filters, notifications, and CSV export
- Responsive dashboard, installation guide, live widget preview, and help center
- Self-contained embeddable script at `/widget.js`
