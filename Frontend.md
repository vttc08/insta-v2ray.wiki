# Frontend

This file contains the frontend documentation for Insta-V2Ray.

## Default Frontend

The default frontend is a simple web dashboard that allows you to manage your V2Ray nodes and tunnels. 

### Screenshot

![alt text](image-2.png)

### Features and Usage

Login screen. Use the `API_PASSWORD` from the `.env` file to log in. Custom login page can be implemented later.

Main Dashboard. Displays available tunnel providers and their status.
- ▶️: when clicked, this will cause the backend to reset/start all tunnel providers (regardless of their current status and whether it's selected below)
- 🚫: when clicked, this will cause the backend to stop all tunnel providers.
- **Logoff**: when clicked, this will log you out of the dashboard.
- **View Logs**: opens the [log viewer](#logging) page.
- **Providers**: Checkbox showing available Tunnel providers to enable/disable, this will only affect `Reset selected providers` button, when clicked, it will reset/start all selected providers.

Tunnels. Displays active tunnels and their status.
- **Refresh**: Refreshes the tunnel status.
- **Copy**: This will copy all tunnel's V2Ray URL format for bulk import

#### Individual tunnels.

![alt text](image-3.png)

Each tunnel has a start and stop button to control its status and a QR Code button to show the tunnel's QR code and additional information.
- clicking the URL or the clipboard button will copy the tunnel's V2Ray URL format
- the tunnel's public URL will be displayed as well for easy review

You can click the QR code button or the tunnel text to open the detailed view.

![alt text](image-9.png)

The page will show the QR Code and information such as creation time and expiry time (if applicable).
- you can click the `Perma` button to the tunnel will never expire
- you can adjust the slider to set a custom time (in minutes) of when the tunnel will expire

#### Logging

![alt text](image-10.png)

The logging page aggregates logs from all components by reading the `app.log` file. You can filter logs by level and provider name.

### Troubleshooting

Please refer to the [Troubleshooting](Troubleshooting) page for common issues and solutions.
