---
id: kane-ai-network-assertions
title: Network Logs Assertions
hide_title: false
sidebar_label: Network Logs Assertions
description: In this detailed guide, you will learn how you can add network logs assertions in your tests.
keywords:
  - network
  - network logs assertion
  - assertion
  - url pattern
  - dynamic url
  - wildcard
  - regex
  - testmu ai kaneai
url: https://www.testmuai.com/support/docs/kane-ai-network-assertions/
site_name: TestMu AI
slug: kane-ai-network-assertions/
canonical: https://www.testmuai.com/support/docs/kane-ai-network-assertions/
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import BrandName, { BRAND_URL } from '@site/src/component/BrandName';


<script type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify({
    "@context": "https://schema.org",
    "@type": [
      "Article",
      "TechArticle"
    ],
    "mainEntityOfPage": {
      "@type": "WebPage",
      "@id": "https://www.testmuai.com/support/docs/kane-ai-network-assertions/"
    },
    "headline": "Network Logs Assertions",
    "description": "In this detailed guide, you will learn how you can add network logs assertions in your tests.",
    "url": "https://www.testmuai.com/support/docs/kane-ai-network-assertions/",
    "image": {
      "@type": "ImageObject",
      "url": "https://www.testmuai.com/support/assets/images/og-images/testmuai-documentation-og.webp",
      "width": 1200,
      "height": 630
    },
    "inLanguage": "en",
    "articleSection": "KaneAI",
    "keywords": [
      "network",
      "network logs assertion",
      "assertion",
      "url pattern",
      "dynamic url"
    ],
    "author": {
      "@type": "Organization",
      "@id": "https://www.testmuai.com/#organization",
      "name": "TestMu AI",
      "url": "https://www.testmuai.com/"
    },
    "publisher": {
      "@type": "Organization",
      "@id": "https://www.testmuai.com/#organization",
      "name": "TestMu AI",
      "alternateName": [
        "TestMuAI",
        "TestMu",
        "LambdaTest"
      ],
      "url": "https://www.testmuai.com/",
      "logo": {
        "@type": "ImageObject",
        "url": "https://www.testmuai.com/logo.png"
      },
      "sameAs": [
        "https://www.linkedin.com/company/testmu-ai/",
        "https://x.com/testmuai",
        "https://www.youtube.com/@TestMuAI"
      ]
    },
    "dateModified": "2026-11-30"
  }) }}
/>
# Network Logs Assertions
The **Network Logs Assertions** feature in KaneAI enables you to test and validate the behavior of your application at the **network layer**.  
This is useful when you need to ensure that API calls, response codes, payloads, or request timings meet expected conditions during your test executions.  

## Let's see how to add Network Logs Assertions in a Test

- **Start a test session** (Desktop Web, Mobile Web, or Mobile App).

- For **Mobile Web** and **Mobile App** sessions, you need to enable the **Capture Network Logs** toggle before starting your session. Navigate to **Advanced Settings** > **Session Settings** and turn on the **Capture Network Logs** option.

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/capture-network-logs.png').default} alt="Image" className="doc_img img_center"/>

- All network calls are automatically recorded in the background as you navigate through your application. You can see the Network calls made so far through the **Assert Network Logs** option available in the " / " commands.

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/hit-network-req.png').default} alt="Image" className="doc_img img_center"/>

- Here you will find all the Network requests made in this session so far and **having the Json data format**, you can filter the requests on basis of **Status Code** or **HTTP Methods**:

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/network-logs.png').default} alt="Image" className="doc_img img_center"/>

:::note Latest call used for assertions
If the same API is called multiple times, KaneAI uses only the **latest matching call** available when the assertion step runs. This applies even if you selected an earlier call in the network logs; selecting that entry does not make the assertion validate the earlier call.

For example, if `GET /user` returns `Rahul` on the first call and `Priya` on the second, an assertion added from either entry checks the latest call, which returns `Priya`.

If the assertion has a [URL pattern](#match-a-url-that-changes-between-runs), KaneAI uses the latest call with the same method whose URL matches the pattern.
:::

- Select the specific key's that you want to add in the assertion from the **Request Headers**. 

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/network-log-headers.png').default} alt="Image" className="doc_img img_center"/>

- To add **Request** or **Response blocks** in assertions click on the `Add Assertion` button. All the chosen values will be validated in a single step.  

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/network-log-response.png').default} alt="Image" className="doc_img img_center"/>

- Once added, the request will be stored as a **variable**. KaneAI then makes assertions based on this variable. 

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/network-assertion-block.png').default} alt="Image" className="doc_img img_center"/>

### How to validate a specific object in request or response of an API?

- You can reuse the request later in your test using the familiar `{{variable}}` syntax.  

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/network-req-variable.png').default} alt="Image" className="doc_img img_center"/>

- The stored variable is in **JSON format**, so you can easily access nested values with dot-notation (e.g., `header.status`).  

<img loading="lazy" src={require('../assets/images/kane-ai/features/network-assertions/child-variables.png').default} alt="Image" className="doc_img img_center" style={{width: '60%'}}/>

## Match a URL That Changes Between Runs

Some API URLs contain a value that changes on every run, such as a payment ID or an order ID:

```text
https://api.example.com/api/v1/payments/config?identifier=15358923
```

By default, a network assertion looks for a call with the exact URL captured when you authored it. When the next run creates a new ID, no call has that URL, so the assertion has no call to check and the variables that read from it come back empty.

A **URL pattern** solves this. You mark the part of the URL that changes, and on every later run KaneAI uses the call whose URL matches the pattern. The pattern is used when you re-run the test during authoring, in test runs and in generated code.

:::note
Available on **Desktop Web**, **Mobile Web**, and **Mobile App** sessions in the Classic experience.
:::

### Add a URL Pattern

1. Open **Assert Network Logs** from the " / " commands and select the call.
2. On the **Header** tab, select **Request URL**, along with any other keys you want to check.
3. Click the pattern button (`.*`) next to **Request URL**. The pattern editor opens with the captured URL already filled in.
4. Choose **Wildcard** or **Regex**, and edit the URL as described below. A check under the field tells you whether the pattern matches the selected call. An invalid regex shows an error and cannot be saved.
5. Click **Save**, then **Add assertion**.

In the added step, the Request URL condition reads `request.url matches <pattern>` instead of `request.url equals <URL>`.

### Wildcard Patterns

In **Wildcard** mode, `*` matches any run of characters and everything else is matched as written, so `?`, `.` and `/` need no escaping. Replace the part of the URL that changes with `*`. To do this quickly, select the value in the field and use the replace-with-wildcard option.

| Captured URL | Pattern | Matches |
|---|---|---|
| `https://api.example.com/api/v1/payments/config?identifier=15358923` | `https://api.example.com/api/v1/payments/config?identifier=*` | Any payment ID |
| `https://api.example.com/api/v1/orders/98765/status` | `https://api.example.com/api/v1/orders/*/status` | Any order ID |

A single `*` can span several parts of the URL, including `/`. For example, `https://api.example.com/files/*` matches both `https://api.example.com/files/123` and `https://api.example.com/files/2026/11/123`. Keep the fixed parts of the URL in the pattern so that it matches only the call you mean.

### Regex Patterns

Use **Regex** when the rule is more specific than "any value", for example a payment ID that is always digits:

```text
https://api\.example\.com/api/v1/payments/config\?identifier=\d+
```

A regex must match the whole URL, not just part of it, so `payments/config` alone does not match the call above. In a regex, characters such as `.` and `?` have special meanings, so escape them with `\` to match them as written.

### How a Run Picks the Call

On each run, KaneAI looks for calls with the same HTTP method whose URL matches the pattern, and uses the latest one. The other conditions in the step and the stored variable all read from that call. A pattern that is too broad can match a different call with the same method, so make it only as broad as the changing value requires.

Assertions without a pattern keep matching the exact URL, as before.

:::caution Editing a step that has a URL pattern
When you edit a network assertion step that has a URL pattern, the pattern is not shown and cannot be changed, and saving the edit turns the Request URL condition back into an exact match. To change a pattern, delete the step and add the assertion again.
:::



## Reuse an Assertion Across Tests

A network assertion can be included in a reusable **module**, so the same network-layer check runs in every test that imports it instead of being authored again each time. The assertion travels as a single step with all of its conditions, and it is re-evaluated against each importing test's own live traffic on every run.

:::note
Available on **Desktop Web**, **Mobile Web**, and **Mobile App** sessions in the Classic experience.
:::

See [Include a Network Assertion in a Module](/support/docs/kane-ai-modules/#include-a-network-assertion-in-a-module).
