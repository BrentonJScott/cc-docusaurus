---
slug: "/platform/capsules/dns-and-url-reference"
title: "DNS and URL terms reference"
description: "Definitions of URL parts and DNS and web protocol terms used when you add a custom domain to a Capsule."
doc_type: reference
relates_to:
  # DNS behaviour is platform-side and is not in this repo.
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/pages/dash-domains/**
      - src/app/features-legacy/dashboard/components/domain-route-details/**
---

import DocCardList from '@theme/DocCardList';

# DNS and URL terms reference

Definitions of URL parts and DNS and web protocol terms used when you add a custom domain to a Capsule.

## Overview

These terms apply when you configure a custom domain for a Capsule. A root domain contains only the second-level domain and top-level domain, such as `example.com`. A subdomain sits before the root domain, such as `app.example.com`.

## URL parts

| Term | Meaning | Example |
| --- | --- | --- |
| **URL** | A web address used to locate a resource on the internet. | `https://www.example.com` |
| **Subdomain** | The part of a URL before the main domain name, often used to organise services or sections. | `www`, `hr` |
| **Second-level domain (SLD)** | The core name of the domain, between the subdomain and the TLD. | `example` |
| **Top-level domain (TLD)** | The final part of the domain name. It often indicates a purpose or location. | `.com`, `.org`, `.co.za` |
| **Root domain** | The SLD and TLD together, without any subdomain. | `example.com` |

## DNS records

| Term | Meaning |
| --- | --- |
| **Domain registrar** | A company that sells and manages domains. |
| **A record** | Routes a domain to an IP address, such as `example.com` to `123.456.567.8`. |
| **CNAME record** | Also known as an alias. Routes a subdomain to another domain name, such as `mail.example.com` to `mail.google.com`. |
| **Wildcard subdomain** | Routes all undefined subdomains of a domain to one destination. Wildcard subdomains are not supported for Capsules. |

## HTTP and SSL

| Term | Meaning |
| --- | --- |
| **HTTP** | The protocol used to transfer data from a server, such as a web application, to a client, such as a browser. |
| **HTTPS** | A secure version of HTTP that encrypts data between the server and client. |
| **SSL certificate** | Authenticates a domain and enables encrypted communication over HTTPS. |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/platform/capsules/how-to-add-a-custom-domain/', label: '🛠️ Add a custom domain', description: 'Add a domain and set up its DNS records.'},
    {type: 'link', href: '/docs/platform/capsules/what-is-a-capsule/', label: '💡 What is a Capsule', description: 'The deployable unit that hosts your domain.'},
  ]}
/>
