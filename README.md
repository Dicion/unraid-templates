# Unraid templates

Templates for Unraid's Community Applications.

| App | Template |
|---|---|
| [Base Power Dashboard](https://github.com/Dicion/base-power-dashboard) | [base-power-dashboard.xml](templates/base-power-dashboard.xml) |

For help with an app, open an issue on that app's own page.

## Trying a template before it is in the Apps tab

On the Unraid server, open a terminal and run:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-base-power-dashboard.xml https://raw.githubusercontent.com/Dicion/unraid-templates/main/templates/base-power-dashboard.xml
```

Then go to **Docker**, **Add Container**, and choose **base-power-dashboard** under Template.
