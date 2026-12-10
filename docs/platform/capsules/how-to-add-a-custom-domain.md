---
slug: "/platform/capsules/how-to-add-a-custom-domain"
title: "Add a Custom Domain to a Capsule"
description: "Add a custom domain or subdomain to a Capsule on Code Capsules. Configure DNS A and CNAME records to point your domain at your app."
doc_type: how-to
relates_to:
  - repo: TODO
    paths:
      - TODO
---

# Add a Custom Domain to a Capsule

Add a custom domain or subdomain to a Capsule on Code Capsules. Configure DNS A and CNAME records to point your domain at your app.

## Prerequisites

You need a custom domain you own, such as `example.com`, and access to its DNS settings at your domain registrar. For the URL and DNS terms used here, see the [DNS and URL Terms Reference](/docs/platform/capsules/dns-and-url-reference/).

## Add a custom domain

1. **Open the Domains tab**

   The **Domains** tab contains all information about a Capsule's domain, including the option to add a custom domain. Each Capsule can route to only one root domain.

2. **Add the custom domain**

   Click the yellow **+** button in the top-right corner of the dashboard. Copy and save the **Static IP address**. Click **Add Custom Domain**, and enter your root domain in the **Domain Name** field, for example `example.com`. Do not include a subdomain. Click **Create Domain**.

3. **Create an A record**

   Log in to your domain registrar's dashboard and find the DNS settings for your custom domain. Add an A record that points to the static IP address you saved:

   | Record Type | Name | IPv4 Address          |
   | ----------- | ---- | --------------------- |
   | A Record    | @    | `provided-IP-Address` |

   Here, `@` refers to your root domain, and `provided-IP-Address` is the static IP address from Code Capsules. Consult your registrar's documentation for how to add A records.

4. **Add a subdomain**

   Make sure your custom domain has an A record pointing to your application first. Each application supports a maximum of five subdomains. Wildcard subdomains are not supported. Click **+** in the top-right corner of the dashboard, click **Add Custom Domain**, enter the subdomain in the **Domain Name** field, and click **Create Domain**.

5. **Create a CNAME record**

   Log in to your registrar's dashboard, find the DNS settings for your domain, and add a CNAME record for the subdomain:

   | Record Type | Name        | Host/Target        |
   | ----------- | ----------- | ------------------ |
   | CNAME       | `subdomain` | `your-root-domain` |

   Here, `subdomain` is the subdomain you added, such as `app` or `www`, and `your-root-domain` is the root domain with the A record. You need a separate CNAME record for each subdomain.

6. **Remove a domain or subdomain**

   Go to the Capsule's **Domains** tab. All associated domains and subdomains are listed in the right-hand panel. Click the trash can icon next to the domain or subdomain you want to remove. Removing a domain does not update or delete its DNS records. If you removed a root domain, update its A record at your registrar. If you removed a subdomain, delete its CNAME record.

## Troubleshooting

<details>
<summary>My custom domain doesn't open the app yet</summary>

DNS changes can take several hours to propagate. Wait, then check that the A record for your root domain and the CNAME record for each subdomain point to the values shown on the **Domains** tab.

</details>
