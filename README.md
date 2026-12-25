# MagedIn_TrojanRequestBlocker Extension for Magento 2

Blocks requests that try to inject Magento template code through the customer and order fields, the technique known as TrojanOrder. It answers them with "403 Forbidden" before Magento reads their content.

It is an extra layer of protection. **It does not replace the security updates of Magento.** Keep the store updated, because the updates are what fixes the flaws.

[![Magento 2 Coding Standard](https://github.com/magedin/magento2-module-trojan-request-blocker/actions/workflows/coding-standard.yml/badge.svg)](https://github.com/magedin/magento2-module-trojan-request-blocker/actions/workflows/coding-standard.yml)

## Compatibility

- Magento 2.4
- PHP 7.4 or newer

The current version was tested on Magento 2.4.9, 2.4.8 and 2.4.7, with the Luma and Hyvä themes.

## Context

Have you ever seen any order like the following one in your Magento 2 website?

![alt text](https://github.com/magedin/magento2-module-trojan-request-blocker/blob/master/.github/assets/images/trojan_orders_in_magento2.jpg?raw=true)

In the fast-paced world of eCommerce, security is paramount.
Recently some Magento 2 websites encountered a serious security threat.
Their Magento stores were targeted by trojan orders attempting to exploit vulnerabilities within Magento’s system.
The attackers tried to inject malicious code through customer fields, such as the First Name and Last Name fields, with the aim of executing code when rendering the page.

## Installation

```bash
> composer require magedin/module-trojan-request-blocker
> php bin/magento module:enable MagedIn_TrojanRequestBlocker
> php bin/magento setup:upgrade
> php bin/magento setup:di:compile
```

In production mode, also run `bin/magento setup:static-content:deploy`.

## What Is Checked

- Every request that can change data (POST, PUT, PATCH and DELETE) on the storefront, REST, SOAP and GraphQL.
- The body, the names and values of the form fields, the address and the names of the files sent.
- The text is also checked after undoing the URL, JSON, GraphQL and XML encodings.

What is not checked:

- Requests that only read (GET).
- The admin panel, and API calls made with the token of an administrator or an integration. They create pages, blocks and emails, whose content has template directives.
- The content of the files sent.

A request is blocked when it has:

- the opening of a template directive, such as `{{var`, `{{if` or `{{block`;
- one of the terms listed in `etc/di.xml`;
- one of the terms added by the store.

## Configuration

Go to **Stores > Configuration > Advanced > System > Trojan Request Blocker**.

| Field | What it does |
|---|---|
| Enable Blocker | Turns the protection on or off in every store view. It is on by default. |
| Additional Patterns | Extra blocked terms, one per line. |

You can also put terms in the file `var/.terms_blacklist`, one per line.

A term needs at least 3 characters, and upper and lower case are the same. Avoid common words: a customer who types a blocked term cannot check out. Prefer terms with 6 characters or more, because shorter ones can appear by chance in the tokens of payment methods.

## Blocked Requests

Each block is recorded in `var/log/magedin_trojan_request_blocker.log`, with the term, the method, the path, the IP address and the `X-Forwarded-For` header. The content of the request is not recorded, because it can have personal data. The customer sees the message in the language of the store, when there is a translation. English and Brazilian Portuguese are included.

The IP address is the one that Magento itself uses. Behind a proxy or CDN it can be the address of the proxy: configure `Magento\Framework\HTTP\PhpEnvironment\RemoteAddress` in `di.xml` with your trusted header and proxies. The `X-Forwarded-For` header can be forged by the client, so do not ban an address only because of it.

If a legitimate request is blocked, look for the term in that log and remove it from the settings or from the file.

## Background

[Protecting Your Magento Store from Trojan Orders: Introducing the Trojan Request Blocker](https://wp.me/p8DGlE-2k5)

## Further Reading

- [Adobe Commerce merchants to be hit with TrojanOrders this season](https://sansec.io/research/trojanorder-magento)
- [Magento stores targeted in massive surge of TrojanOrders attacks](https://www.bleepingcomputer.com/news/security/magento-stores-targeted-in-massive-surge-of-trojanorders-attacks/)
- [Surge in TrojanOrders Attacks on Magento 2 E-commerce Sites](https://cyberfraudcentre.com/surge-in-trojanorders-attacks-on-magento-2-e-commerce-sites)
- [Magento 2: Fake customer order came through with weird code instead of customer name](https://magento.stackexchange.com/questions/358839/magento-2-fake-customer-order-came-through-with-weird-code-instead-of-customer)
- [Despite "Allow Guest Checkout" set to "No" it's possible to place a guest order with the guest-carts REST API #36691](https://github.com/magento/magento2/issues/36691)

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

<br>

<div style="text-align: center;">
    <a href="https://github.com/magedin/magento2-module-trojan-request-blocker">
        <img src="https://raw.githubusercontent.com/magedin/assets/c0cd4f15cee6580c6c96848400cf089e91417529/images/logo/magedin_horizontal.svg?raw=true" width="200" alt="MagedIn Technology" title="MagedIn Technology"/>
    </a>
</div>
