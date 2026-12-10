---
doc_type: explanation
slug: "/enterprise/vmware"
description: "Deploy Code Capsules on VMware infrastructure with dedicated enterprise clusters for your organisation."
title: "Run a PaaS on VMware — Enterprise Deployment"
relates_to:
  - repo: TODO
    paths:
      - TODO
sidebar_label: "VMware"
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# Run Code Capsules on VMware

Enterprise on VMware runs Code Capsules on infrastructure you operate in your data centre or private cloud.

## Overview

Enterprise on VMware is coming soon. Clusters will target VMware estates you control rather than public cloud accounts.

## Why it matters

VMware deployment addresses workloads that cannot move to public cloud, air-gapped environments, and teams with existing vSphere operations skills.

## How it works

The platform installs onto VMware resources in your environment. Capsules run on that estate while Code Capsules provides the same deployment and management model as hosted Code Capsules.

## When to use it

Choose VMware enterprise when policy requires on-premises or private-cloud hosting. Use public-cloud enterprise options when your estate is already on AWS, Azure, or GCP.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/enterprise', label: '💡 Enterprise overview', description: 'All enterprise deployment targets.'},
    {type: 'link', href: '/products/enterprise-clusters/overview', label: '📋 Enterprise clusters', description: 'Dedicated cluster reference.'},
    {type: 'link', href: '/platform/what-is-code-capsules', label: '💡 Hosted platform', description: 'Multi-tenant Code Capsules alternative.'},
  ]}
/>