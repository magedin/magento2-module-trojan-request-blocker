# Changelog

## Unreleased

### Changed
- The log has the address of the connection, as Magento sees it, and the `X-Forwarded-For` header in a separate field.
- The settings recommend terms with 6 characters or more.

### Fixed
- The checks cover more forms of the same text, the names of the form fields and all the template directives of Magento.
- The message of a blocked request is translated. Added the Brazilian Portuguese translation.

## 1.1.0

### Changed
- A blocked request now gets "403 Forbidden", in JSON for REST, GraphQL and Ajax, instead of an error 500 with a report file.
- Blocked requests are recorded in `var/log/magedin_trojan_request_blocker.log`, without the content of the request.
- The opening of any template directive is blocked. The built-in terms `base64_`, `gettemplate` and `.filter(` became more specific, because they also matched legitimate text.
- Terms ignore the letter case, and terms with fewer than 3 characters are ignored.
- The settings are global. The values by website and store view were shown in the admin but never used.

### Fixed
- Multipart forms, encoded text and the address of the request are also checked.
- PATCH and DELETE requests are also checked.
- The admin panel and the API calls of administrators and integrations are no longer blocked.
- A `var/.terms_blacklist` file that cannot be read no longer stops the store.
