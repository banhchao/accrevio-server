# Accrevio on your own server

Your Accrevio books on a Cloudflare account that belongs to you, so you can open them in a web browser and share them between devices. It's optional: the app works without it.

It's for people who use the Accrevio app. The full guide is at https://banhchao.com/accrevio/server/.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/banhchao/accrevio-server)

## Set it up

1. In Cloudflare, open Storage & databases, then R2, and add the R2 subscription. Your receipt photos go there. The first 10 GB are free, but Cloudflare asks for a payment method.
2. Press the Deploy to Cloudflare button above. Cloudflare copies this project to your own GitHub or GitLab account.
3. Choose a password of 12 characters or more for ACCREVIO_PASSWORD, then deploy.
4. Open the address Cloudflare gives you, which ends in workers.dev, and sign in with the password.
5. In Accrevio, open Settings, Share your books, then Use your own server, and tap Scan the Code. On your server's website, open Settings and choose Connect a device to show the code.

If you'd rather use a terminal: `npm install`, `npx wrangler deploy`, then `npx wrangler secret put ACCREVIO_PASSWORD`.

## Good to know

- Anyone with the password can see and change your books. To change it, change the ACCREVIO_PASSWORD secret in Cloudflare, under your Worker's Settings.
- Keep making backups in the app. Sharing copies every change, mistakes included.
- Your copy on GitHub or GitLab holds the server's code, never your books or your password.

## Update it

This is version 1. Your server's website shows its own version at the bottom of Settings. It doesn't update itself. Accrevio tells you, in Settings under Share your books, when a newer one is out.

1. Make a backup in the app.
2. Here, open `accrevio.js` and press its Download button.
3. In your own copy on GitHub or GitLab, upload that file over the old `accrevio.js` and commit it.
4. Cloudflare builds it and puts it live in a minute or two. Your books, your password, and your connected devices stay as they are.

## License

For keeping your own books only. See [LICENSE.md](LICENSE.md). It includes open-source software, credited in [NOTICE.md](NOTICE.md).
