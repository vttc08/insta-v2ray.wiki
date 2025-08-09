# Frontend

This file contains the frontend documentation for Insta-V2Ray.

## Default Frontend

The default frontend is a simple web dashboard that allows you to manage your V2Ray nodes and tunnels. 

### Screenshot

![alt text](image-2.png)

### Features and Usage

Login screen. Use the `API_PASSWORD` from the `.env` file to log in. Custom login page can be implemented later.

Main Dashboard. Displays available tunnel providers and their status.
- **救命**: when clicked, this will cause the backend to reset/start all tunnel providers (regardless of their current status and whether it's selected below)
- **逃跑**: when clicked, this will cause the backend to stop all tunnel providers.
- **Logoff**: when clicked, this will log you out of the dashboard.
- **Providers**: Checkbox showing available Tunnel providers to enable/disable, this will only affect `Reset selected providers` button, when clicked, it will reset/start all selected providers.

Tunnels. Displays active tunnels and their status.
- **Refresh**: Refreshes the tunnel status.
- **Copy**: This will copy all tunnel's V2Ray URL format for bulk import

Individual tunnels.

![alt text](image-3.png)

Each tunnel has a start and stop button to control its status.
- clicking the URL or the clipboard button will copy the tunnel's V2Ray URL format
- the tunnel's public URL will be displayed as well for easy review

### Troubleshooting

Please refer to the [Troubleshooting](Troubleshooting.md) page for common issues and solutions.
