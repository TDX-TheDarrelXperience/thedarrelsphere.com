# Taking thedarrelsphere.com live (before Solo shuts down Nov 30)

## 1. Host it free on GitHub Pages (about 10 minutes)
1. Sign in at github.com and create a new **public** repository named `thedarrelsphere.com`.
2. Choose **Add file → Upload files** and drag in everything from this folder: index.html, 404.html, blog.html, sphere-llc.html, CNAME, robots.txt, sitemap.xml. Commit.
3. Open **Settings → Pages**. Under Source, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Under **Custom domain**, enter `thedarrelsphere.com` and save. (The CNAME file already contains it.)

## 2. Point the domain at it in Porkbun
1. Go to Domain Management, then thedarrelsphere.com, then **DNS**.
2. **Delete the old Solo records first**: any A, ALIAS or CNAME records on the root (blank host) and on `www`.
3. Choose **Quick Setup → GitHub** and enter your GitHub username when it asks. Porkbun adds the four GitHub A records plus the `www` CNAME.
4. Wait 15–60 minutes. Then go back to GitHub **Settings → Pages** and tick **Enforce HTTPS** once it becomes available.

## 3. Make hello@thedarrelsphere.com work (free)
In Porkbun, open the domain's **Email Forwarding** option and forward `hello@thedarrelsphere.com` to darrelandrewgreen@outlook.com. Send yourself a test email to check it.

## Old links
- /blog and /sphere-llc redirect to the matching sections of the new page.
- Old blog post URLs show a "page has moved" screen that links back home.

## Later (optional)
- Add a contact form with Formspree (free tier): point the form at your Formspree endpoint.
- Point thedarrelsphere.world at the same site, or give it its own page when the white paper is ready.
