Sendora sends and receives email for your system through an API and SMTP,
from your own domain: transactional email, broadcasts and inbound email.
The service runs in Sweden. Start with the [docs](https://sendora.se/docs).

| Language    | Package                                                                                                                            |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| TypeScript  | [`@sendora/sdk`](https://www.npmjs.com/package/@sendora/sdk) on npm                                                                |
| Python      | [`sendora`](https://pypi.org/project/sendora/) on PyPI                                                                             |
| PHP         | [`sendora/sendora-php`](https://packagist.org/packages/sendora/sendora-php) on Packagist                                           |
| Laravel     | [`sendora/sendora-laravel`](https://packagist.org/packages/sendora/sendora-laravel) on Packagist                                   |
| Go          | [`sendora.se/go/sendora`](https://pkg.go.dev/sendora.se/go/sendora)                                                                |
| Java        | `se.sendora:sendora-java` from `maven.sendora.se`                                                                                  |
| Spring Boot | `se.sendora:sendora-spring-boot-starter` from `maven.sendora.se`, and `se.sendora:sendora-spring-boot-starter-test` for your tests |
| .NET        | [`Sendora`](https://www.nuget.org/packages/Sendora) on NuGet                                                                       |

For coding agents, [`sendora-plugin`](https://github.com/sendora-se/sendora-plugin)
gives Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot CLI and Grok
Build a skill for each SDK and Sendora's MCP server.

Whichever service sends your email, [`smtp-refusals`](https://github.com/sendora-se/deliverability)
says what it means when Gmail, Microsoft 365, Outlook.com or Yahoo refuses
one, and what to do about it.
[`email-header-reader`](https://github.com/sendora-se/deliverability/tree/main/email-header-reader)
reads an email's headers: how long each server took, and whether the email
passed SPF, DKIM and DMARC.
[`swedish-email-templates`](https://github.com/sendora-se/swedish-email-templates)
has six transactional emails in Swedish and English, as React Email
components, HTML and plain text.

The code of those three packages and of the Go, PHP and Laravel ones is
public here, and each takes issues. Never write a key, a recipient's
address or a message's content in an issue. For anything else, write to
support@sendora.se.
