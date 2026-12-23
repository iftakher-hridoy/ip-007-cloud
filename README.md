# 007 Cloud - Internet Speed Test

Browser-based speed test and IP checker. Shows download, upload, ping, jitter, IPv4, IPv6, country flag, location and ISP.

Live domain: https://ip.007-cloud.com

Developed by iFTAKHER_HRiDOY: http://iftakherhridoy.blogspot.com/

## Files

- `index.html` - the whole site (single file, no build step)
- `CNAME` - custom domain for GitHub Pages (`ip.007-cloud.com`)

## Deploy to GitHub Pages

1. Create a public repo on GitHub, for example `ip-007-cloud`.
2. Upload `index.html` and `CNAME` to the repo root.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Enter `ip.007-cloud.com` in **Custom domain** and save.
5. After DNS is verified, enable **Enforce HTTPS**.

## DNS setup

At your domain registrar, add a **CNAME** record:

- Host: `ip`
- Value: `YOUR-GITHUB-USERNAME.github.io`

DNS changes can take a few minutes up to a few hours.
