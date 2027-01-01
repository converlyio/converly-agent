# Cookie consent

Use `converly consent get` to read the chosen website’s settings before a change. Get banner names, IDs, detection, explanations and setup steps from its reply. Never guess a banner or copy a fixed list into the conversation.

Check `converly consent --help` and each command’s `--help` for the installed CLI’s arguments. Select the website explicitly when the account has more than one. If these commands are unavailable, use [rest-api.md](rest-api.md) with existing authorised access, or explain that the installed CLI needs the consent commands.

| Command | Use |
| --- | --- |
| `converly consent get` | Read settings, detected banners and whether saved settings are live. |
| `converly consent enable` | Enable the selected integration after the user agrees. |
| `converly consent settings` | Change only the requested missing-banner, Global Privacy Control or strict-mode setting. |
| `converly consent disable` | Disable the integration after the user agrees. |

Before enabling, read the selected banner’s `enable_explanation` to the user. Before disabling, read its `disable_explanation`. Use `--yes` only after the user has agreed to that change, so the request records `confirmed_with_user: true`. If Converly has not seen the selected banner, hold the enable until the user confirms it is on this website, then use `--banner-confirmed`. Agreement to enable does not by itself confirm an unseen banner.

Use the current `consent_settings.rev` for every change, following the command’s help for how it reads or takes that revision. If settings changed since the read, read them again and explain any changed consequences before proceeding. If the result is uncertain, read the settings before doing anything else. Do not blindly repeat a write.

Settings changes accept only `banner_missing` (`hold` or `send`), `gpc_mode` (`off`, `on` or `legacy`) and `strict` (true or false). They cannot change the integration, OneTrust groups or staff settings. A second integration requires disabling the current one first, with the user’s yes. Follow the returned Wix and older Webflow restrictions.

Follow the returned setup instructions after enable and removal instructions after disable, including the value and guide link. The setting has already been saved at that point. Do not claim the user completed those steps. Say settings are live only when `published_config.state` is `live`. Follow the returned guidance for `pending`, `not_published` or `unavailable`. No flow publication is needed for a consent change. If `history_recorded` is false, explain that the change was saved but its history was not recorded. Do not repeat the change. Offer to contact support after asking.

For an unlisted banner, use the existing support command only after the user agrees. Start its message with “Cookie banner request” and include the banner name and website.

```
converly support --kind question --message "Cookie banner request for <banner name> on <website>" --yes
```
