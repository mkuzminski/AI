# Amazon Seller Central Dashboard

A Blazor .NET 9 server-side interactive web application for Amazon sellers to retrieve, persist, and visualize their inventory data from Amazon Seller Central.

## Overview

The Amazon Seller Central Dashboard provides an intuitive interface for Amazon sellers to:
- Configure Amazon SP-API credentials securely
- Retrieve current inventory data from Amazon Seller Central
- Persist inventory snapshots with date/time stamps
- View and compare historical inventory data
- Track inventory levels across all listed products

## Features

### Current Features (MVP)
- **Setup Page**: Configure and securely store Amazon SP-API credentials
- **Inventory Page**:
  - Grid view of all products with current inventory levels
  - Historical snapshot selection via dropdown
  - Refresh button to fetch latest inventory from Amazon
  - Responsive Bootstrap 5 design

### Planned Features
- Inventory trend visualization with charts
- Low stock alerts and notifications
- Export to Excel/CSV
- Multi-marketplace support
- Automated scheduled refreshes
- Product performance metrics

## Technology Stack

- **Framework**: .NET 9
- **UI Framework**: Blazor Server (Interactive)
- **CSS Framework**: Bootstrap 5
- **Data Storage**: JSON file-based persistence
- **External API**: Amazon SP-API (Selling Partner API)
- **Deployment**: Azure Web App

## Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Amazon Seller Central account
- Amazon SP-API credentials (Client ID, Client Secret, Refresh Token)
- Visual Studio 2022 or Visual Studio Code

## Amazon SP-API Credentials Setup

To use this application, you need to register for Amazon SP-API access:

1. **Register as a Developer**:
   - Go to [Amazon Seller Central](https://sellercentral.amazon.com/)
   - Navigate to Apps & Services > Develop Apps
   - Register as a developer

2. **Create an Application**:
   - Create a new app in the Developer Console
   - Note your Client ID and Client Secret

3. **Generate Refresh Token**:
   - Follow Amazon's [authorization workflow](https://developer-docs.amazon.com/sp-api/docs/authorizing-selling-partner-api-applications)
   - Obtain a Refresh Token for your seller account

4. **Gather Required Information**:
   - Client ID
   - Client Secret
   - Refresh Token
   - Seller ID (from Seller Central settings)
   - Marketplace ID (e.g., ATVPDKIKX0DER for US)
   - AWS Region (e.g., us-east-1)

## Getting Started

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd AI
   ```

2. **Restore dependencies**:
   ```bash
   dotnet restore
   ```

3. **Run the application**:
   ```bash
   dotnet run --project AmazonSellerDashboard
   ```

4. **Open in browser**:
   - Navigate to `https://localhost:5001` or `http://localhost:5000`

### Initial Configuration

1. Navigate to the **Setup** page from the main menu
2. Enter your Amazon SP-API credentials:
   - Client ID
   - Client Secret
   - Refresh Token
   - Seller ID
   - Marketplace ID
   - AWS Region
3. Click **Save Configuration**
4. The credentials will be securely encrypted and stored locally

### Using the Inventory Page

1. Navigate to the **Inventory** page from the main menu
2. Click **Refresh Inventory** to fetch current data from Amazon
3. View all products in the grid with their inventory levels
4. Use the dropdown to select historical snapshots
5. Sort and filter data as needed

## Project Structure

```
AmazonSellerDashboard/
├── Components/
│   ├── Layout/          # Layout components
│   ├── Pages/           # Razor pages (Home, Setup, Inventory)
│   └── Shared/          # Shared components
├── Services/            # Business logic and API integration
├── Models/              # Data models
├── Data/                # Data access layer
└── wwwroot/            # Static files (CSS, JS)
```

## Data Storage

### Configuration Storage
- Location: `%APPDATA%/AmazonDashboard/config.json` (Windows) or `~/.config/AmazonDashboard/config.json` (Linux/Mac)
- Format: Encrypted JSON
- Contains: Amazon SP-API credentials

### Inventory Snapshots
- Location: `%APPDATA%/AmazonDashboard/snapshots/` (Windows) or `~/.local/share/AmazonDashboard/snapshots/` (Linux/Mac)
- Format: JSON
- Naming: `snapshot_YYYYMMDD_HHmmss.json`
- Contains: Full inventory data with metadata

## Development

### Building the Project

```bash
dotnet build
```

### Running Tests

```bash
dotnet test
```

### Publishing for Azure

```bash
dotnet publish -c Release -o ./publish
```

## Deployment to Azure

### Azure Web App Setup

1. **Create Azure Web App**:
   ```bash
   az webapp create --resource-group <resource-group> --plan <app-service-plan> --name <app-name> --runtime "DOTNET|9.0"
   ```

2. **Configure Application Settings**:
   - Set environment variables in Azure Portal
   - Configure persistent storage for data files

3. **Deploy Application**:
   ```bash
   az webapp deployment source config-zip --resource-group <resource-group> --name <app-name> --src <zip-file-path>
   ```

### CI/CD with GitHub Actions

A GitHub Actions workflow is provided for automated deployment. Configure the following secrets:
- `AZURE_WEBAPP_NAME`
- `AZURE_WEBAPP_PUBLISH_PROFILE`

## Security

- Credentials are encrypted using .NET Data Protection API
- HTTPS enforced in production
- No sensitive data logged
- Input validation on all forms
- Secure API communication with Amazon

## Troubleshooting

### Common Issues

**Issue**: "Unable to authenticate with Amazon"
- **Solution**: Verify your credentials in the Setup page. Ensure your Refresh Token is valid and not expired.

**Issue**: "No inventory data displayed"
- **Solution**: Click "Refresh Inventory" to fetch data. Ensure your Amazon account has active listings.

**Issue**: "Application won't start"
- **Solution**: Ensure .NET 9 SDK is installed. Run `dotnet --version` to verify.

## Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes with clear commit messages
4. Submit a pull request

## License

[Specify your license here]

## Support

For issues and questions:
- Create an issue in the GitHub repository
- Contact: [Your contact information]

## Roadmap

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the complete development roadmap and planned features.

## Acknowledgments

- Amazon SP-API Documentation
- .NET and Blazor communities
- Bootstrap team

---

**Version**: 1.0.0 (MVP)
**Last Updated**: 2025-12-09
**Status**: In Development
