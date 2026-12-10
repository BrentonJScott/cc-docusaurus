---
slug: "/platform/capsules/how-to-add-a-custom-domain"
title: "Add a custom domain to a Capsule"
description: "Add a custom domain or subdomain to a Capsule on Code Capsules. Configure DNS A and CNAME records to point your domain at your app."
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/pages/dash-domains/**
      - src/app/features-legacy/dashboard/components/domain-route-details/**
---

# Add a custom domain to a Capsule

Add a custom domain or subdomain to a Capsule on Code Capsules. Configure DNS A and CNAME records to point your domain at your app.

## Prerequisites

You need a custom domain you own, such as `example.com`, and access to its DNS settings at your domain registrar. For the URL and DNS terms used here, see the [DNS and URL terms reference](/docs/platform/capsules/dns-and-url-reference/).

## Steps

1. **Open the Domains tab**

   The **Domains** tab contains all information about a Capsule's domain, including the option to add a custom domain. Each Capsule can route to only one root domain.

2. **Select the + button**

   Select the yellow **+** button in the top-right corner of the dashboard.

3. **Save the static IP address**

   Copy and save the **Static IP address**.

4. **Select Add Custom Domain**

   Select **Add Custom Domain**.

5. **Enter your root domain**

   Enter your root domain in the **Domain Name** field, for example `example.com`. Do not include a subdomain.

6. **Select Create Domain**

   Select **Create Domain**.

7. **Sign in to your registrar**

   Sign in to your domain registrar's dashboard.

8. **Find the DNS settings**

   Find the DNS settings for your custom domain.

9. **Create an A record**

   Add an A record that points to the static IP address you saved:

   | Record Type | Name | IPv4 Address          |
   | ----------- | ---- | --------------------- |
   | A Record    | @    | `provided-IP-Address` |

   Here, `@` refers to your root domain, and `provided-IP-Address` is the static IP address from Code Capsules. Consult your registrar's documentation for how to add A records.

10. **Select the + button**

    Make sure your custom domain has an A record pointing to your application first. Each application supports a maximum of five subdomains. Wildcard subdomains are not supported. Select the yellow **+** button in the top-right corner of the dashboard.

11. **Select Add Custom Domain**

    Select **Add Custom Domain**.

12. **Enter the subdomain**

    Enter the subdomain in the **Domain Name** field.

13. **Select Create Domain**

    Select **Create Domain**.

14. **Sign in to your registrar**

    Sign in to your domain registrar's dashboard.

15. **Find the DNS settings**

    Find the DNS settings for your domain.

16. **Create a CNAME record**

    Add a CNAME record for the subdomain:

    | Record Type | Name        | Host/Target        |
    | ----------- | ----------- | ------------------ |
    | CNAME       | `subdomain` | `your-root-domain` |

    Here, `subdomain` is the subdomain you added, such as `app` or `www`, and `your-root-domain` is the root domain with the A record. You need a separate CNAME record for each subdomain.

17. **Open the Domains tab**

    Go to the Capsule's **Domains** tab. All associated domains and subdomains are listed in the right-hand panel.

18. **Remove the domain or subdomain**

    Select the trash can icon next to the domain or subdomain you want to remove. Removing a domain does not update or delete its DNS records. If you removed a root domain, update its A record at your registrar. If you removed a subdomain, delete its CNAME record.

## Troubleshooting

<details>
<summary>My custom domain doesn't open the app yet</summary>

DNS changes can take several hours to propagate. Wait, then check that the A record for your root domain and the CNAME record for each subdomain point to the values shown on the **Domains** tab.

</details>
