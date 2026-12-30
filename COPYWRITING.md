# MagedIn Trojan Request Blocker for Magento 2

Sales text for the product page. It is based on version 1.1.1: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn Trojan Request Blocker for Magento 2**
- SKU: `MGD-M2XF-SEC-TROJANBLOCKER` (suggested)
- Module name: `MagedIn_TrojanRequestBlocker`
- Composer package: `magedin/module-trojan-request-blocker`
- Promise: **Stops orders and forms that carry template code, before Magento reads them.**

## The problem and who has it

In the attacks known as TrojanOrder, someone writes Magento template code in the name or the address of an order. In a store without the security updates, that code can run.

- Stores that found orders with strange code in the name of the customer.
- Stores that want one more layer of protection next to the updates of Magento.

## Features and benefits

- Checks every request that can change data, in the store pages, REST, SOAP and GraphQL.
- Blocks the opening of template directives and the terms of a list, also when they are encoded.
- You can add your own terms.
- The blocked request gets the answer "403 Forbidden".
- Each block is written to a log, with the term, the path and the IP address, and without the content of the request.

## How it works

1. Install the extension. It is on by default.
2. A request with template code arrives and is refused.
3. Look at the log to see what was blocked.

## Settings and defaults

Stores > Configuration > Advanced > System > Trojan Request Blocker.

| Setting | Default | What it does |
| --- | --- | --- |
| Enable Blocker | Yes | Turns the protection on or off, for every store view |
| Additional Patterns | None | More terms to block, one in each line |

## What people see

**Customer:** Nothing, unless they type a blocked term. In that case, a message in the language of the store.

**Admin:** The settings above. The log is in `var/log/magedin_trojan_request_blocker.log`.

## Luma and Hyvä

Works in both. The extension changes no page.

## Requirements and tested versions

- Magento 2.4 and PHP 7.4 or newer.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3, in Luma and Hyvä: forms, checkout, REST, GraphQL and SOAP. Also in production mode.

Also tested on Adobe Commerce 2.4.9, and on Adobe Commerce 2.4.9 with B2B 1.5.3, in production mode: requests with template code, by REST and GraphQL.

Not tested: PHP 7.4, the Hyvä Checkout product, real payment methods.

## Installation and update

```
composer require magedin/module-trojan-request-blocker
bin/magento module:enable MagedIn_TrojanRequestBlocker
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

Nothing else to know before an update.

## Limits

- **It does not replace the security updates of Magento.** They are what fixes the flaws.
- It does not check the admin or the API calls of administrators and integrations.
- It does not check the content of the files that are sent.
- It does not clean a store that was already attacked.
- A common word in the list of terms can block a real customer.

## Questions and answers

**Does it make the store safe?** It is one more layer. Keep Magento updated.

**What if it blocks a real customer?** The log says which term it was. Remove it from the list.

## SEO

- Title: Trojan Order Blocker for Magento 2 | MagedIn
- Description: Block orders and forms with Magento template code (TrojanOrder) in the store pages, REST and GraphQL. One more layer next to the updates.
- Short description: Refuses requests that carry Magento template code, the technique of the TrojanOrder attacks. One more layer of protection, next to the updates of Magento.

## What changed in 1.1.1

- The checks cover more forms of the same text.
- The message of a blocked request is translated.
- The log has the `X-Forwarded-For` header in its own field.
