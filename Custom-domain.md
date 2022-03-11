To use a custom domain ([cmrcs.org](https://cmrcs.org)) instead of the default one for GitHub Pages ([cmrcs.github.io](https://cmrcs.github.io)), two changes are required.

## Google Domains

We use [Google Domains](https://domains.google) as domain name registrar. The service handles purchasing the domain name and takes care of managing DNS for it.

On [domains.google.com](https://domains.google.com), go to the the [DNS settings](https://domains.google.com/registrar/cmrcs.org/dns). Our domain name is `cmrcs.org`, which is an apex domain (i.e. it has no subdomain like `blog` in `blog.website.com`). According to the [GitHub documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain), we must set an `A` type entry to the GitHub Pages IP addresses. Currently, they are
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
but this may be subject to change in the future.

## GitHub Pages

Navigate to the Pages settings in the GitHub repository and do the following. See the screenshot below for clarification.

1. Add `cmrcs.org` as custom domain value.
2. Wait for the DNS check to give the green tick mark.
3. Enforce HTTPS.

<img width="1113" alt="ghpages" src="https://user-images.githubusercontent.com/13775259/157881992-e012aecb-dec5-4b93-a0e8-904978ff8855.png">

## Troubleshooting

> ⏳ Be patient. Changes to DNS records need time to propagate, so wait at least 24 hours if something is not working as expected.
