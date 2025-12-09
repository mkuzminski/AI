# Amazon Seller Central Dashboard - Project Plan

## Project Overview

**Project Name**: Amazon Seller Central Dashboard
**Type**: Blazor .NET 9 Server-Side Interactive Web Application
**Target Platform**: Azure Web App
**Primary Purpose**: Retrieve, persist, and visualize Amazon Seller Central inventory data

## Technology Stack

### Core Technologies
- **.NET 9** - Latest .NET framework
- **Blazor Server** - Interactive server-side rendering
- **Bootstrap 5** - Modern responsive UI framework
- **C#** - Primary programming language

### Data Storage
- **JSON Files** - For persisting inventory snapshots and configuration
- **File System** - Local disk storage for data persistence

### External Integration
- **Amazon SP-API (Selling Partner API)** - For retrieving seller central data
- **LWA (Login with Amazon)** - For authentication

### Development Tools
- **Visual Studio 2022** or **Visual Studio Code**
- **.NET CLI** - For project scaffolding and builds
- **Git** - Version control

### Deployment
- **Azure Web App** - Cloud hosting platform
- **Azure App Service** - For web application hosting

## Project Architecture

### Layered Architecture

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│    (Blazor Components + Bootstrap)      │
├─────────────────────────────────────────┤
│         Business Logic Layer            │
│    (Services + Business Rules)          │
├─────────────────────────────────────────┤
│         Data Access Layer               │
│  (Repository Pattern + File Storage)    │
├─────────────────────────────────────────┤
│         External Integration            │
│      (Amazon SP-API Client)             │
└─────────────────────────────────────────┘
```

### Project Structure

```
AmazonSellerDashboard/
├── AmazonSellerDashboard/              # Main Blazor project
│   ├── Components/
│   │   ├── Layout/
│   │   │   ├── MainLayout.razor
│   │   │   ├── NavMenu.razor
│   │   │   └── MainLayout.razor.css
│   │   ├── Pages/
│   │   │   ├── Home.razor
│   │   │   ├── Setup.razor
│   │   │   └── Inventory.razor
│   │   └── Shared/
│   │       ├── LoadingSpinner.razor
│   │       └── ErrorAlert.razor
│   ├── Services/
│   │   ├── IAmazonApiService.cs
│   │   ├── AmazonApiService.cs
│   │   ├── IConfigurationService.cs
│   │   ├── ConfigurationService.cs
│   │   ├── IInventoryDataService.cs
│   │   └── InventoryDataService.cs
│   ├── Models/
│   │   ├── AmazonCredentials.cs
│   │   ├── InventorySnapshot.cs
│   │   ├── ProductInventory.cs
│   │   └── SnapshotMetadata.cs
│   ├── Data/
│   │   ├── IDataRepository.cs
│   │   └── FileDataRepository.cs
│   ├── wwwroot/
│   │   ├── css/
│   │   │   └── app.css
│   │   ├── js/
│   │   └── favicon.ico
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── Program.cs
│   └── AmazonSellerDashboard.csproj
├── AmazonSellerDashboard.Tests/        # Unit tests project
├── .gitignore
├── README.md
├── PROJECT_PLAN.md
└── AmazonSellerDashboard.sln
```

## Feature Requirements

### Phase 1: Foundation & Setup (MVP)

#### 1.1 Project Initialization
- [x] Create project plan
- [ ] Initialize .NET 9 Blazor Server project
- [ ] Set up Bootstrap 5 integration
- [ ] Configure project dependencies
- [ ] Create initial project structure

#### 1.2 Setup Page (Authentication Configuration)
- [ ] Create Setup.razor page
- [ ] Design form for Amazon SP-API credentials:
  - Client ID
  - Client Secret
  - Refresh Token
  - Seller ID
  - Marketplace ID
  - AWS Region
- [ ] Implement form validation
- [ ] Create ConfigurationService for credential management
- [ ] Implement secure credential persistence to disk (encrypted)
- [ ] Add credential loading on application startup
- [ ] Add test connection functionality

#### 1.3 Data Persistence Layer
- [ ] Create file-based repository pattern
- [ ] Implement JSON serialization for configurations
- [ ] Implement JSON serialization for inventory snapshots
- [ ] Create data models:
  - AmazonCredentials
  - InventorySnapshot
  - ProductInventory
  - SnapshotMetadata
- [ ] Set up data directory structure (~/AppData/AmazonDashboard/ or /data/)
- [ ] Implement file naming convention with timestamps

### Phase 2: Amazon API Integration

#### 2.1 Amazon SP-API Client Setup
- [ ] Install Amazon SP-API SDK NuGet packages
- [ ] Create IAmazonApiService interface
- [ ] Implement authentication flow (LWA token exchange)
- [ ] Implement API client initialization
- [ ] Add error handling and retry logic
- [ ] Implement rate limiting compliance

#### 2.2 Inventory Retrieval
- [ ] Implement GetInventorySummaries API call
- [ ] Parse and map API responses to domain models
- [ ] Handle pagination for large inventory lists
- [ ] Implement error handling for API failures
- [ ] Add logging for API interactions

### Phase 3: Inventory Page & Visualization

#### 3.1 Inventory Page UI
- [ ] Create Inventory.razor page
- [ ] Design Bootstrap 5 responsive grid/table layout
- [ ] Implement table columns:
  - Product SKU
  - Product Name/Title
  - ASIN
  - FNSKU (if FBA)
  - Available Quantity
  - Inbound Quantity (if applicable)
  - Reserved Quantity
  - Last Updated
  - Snapshot Selection (dropdown)
- [ ] Add sorting functionality to columns
- [ ] Add search/filter functionality
- [ ] Implement pagination for large datasets

#### 3.2 Snapshot Management
- [ ] Create dropdown for historical snapshot selection
- [ ] Load and display snapshot metadata (date/time)
- [ ] Implement snapshot switching functionality
- [ ] Add "Refresh Inventory" button
- [ ] Implement refresh workflow:
  1. Call Amazon API
  2. Create new snapshot with timestamp
  3. Persist to disk
  4. Update dropdown with new option
  5. Display latest data
- [ ] Add loading indicators during refresh
- [ ] Add success/error notifications

### Phase 4: UI/UX Enhancements

#### 4.1 Navigation & Layout
- [ ] Create responsive navigation menu
- [ ] Implement MainLayout with Bootstrap 5
- [ ] Add breadcrumb navigation
- [ ] Create professional header/footer
- [ ] Add application logo and branding

#### 4.2 User Experience
- [ ] Add loading spinners for long operations
- [ ] Implement toast notifications for user feedback
- [ ] Add confirmation dialogs for destructive actions
- [ ] Implement responsive design for mobile/tablet
- [ ] Add keyboard shortcuts for common actions
- [ ] Create help tooltips for complex features

### Phase 5: Error Handling & Validation

#### 5.1 Error Management
- [ ] Implement global error handling
- [ ] Create error boundary components
- [ ] Add user-friendly error messages
- [ ] Implement logging framework (Serilog)
- [ ] Add application insights for monitoring

#### 5.2 Validation
- [ ] Validate Amazon credentials before saving
- [ ] Validate API responses
- [ ] Add input validation on forms
- [ ] Implement data integrity checks

### Phase 6: Testing

#### 6.1 Unit Tests
- [ ] Set up xUnit test project
- [ ] Write tests for services
- [ ] Write tests for data repositories
- [ ] Mock Amazon API for testing
- [ ] Achieve >70% code coverage

#### 6.2 Integration Tests
- [ ] Test end-to-end credential storage/retrieval
- [ ] Test snapshot creation workflow
- [ ] Test API integration (with test credentials)

### Phase 7: Azure Deployment

#### 7.1 Azure Configuration
- [ ] Create Azure Web App resource
- [ ] Configure application settings in Azure
- [ ] Set up connection strings (if needed)
- [ ] Configure persistent storage for data files
- [ ] Set up environment variables

#### 7.2 CI/CD Pipeline
- [ ] Create GitHub Actions workflow (or Azure DevOps)
- [ ] Set up automated builds
- [ ] Configure deployment to Azure
- [ ] Implement staging environment
- [ ] Set up production deployment

#### 7.3 Production Preparation
- [ ] Implement security headers
- [ ] Enable HTTPS enforcement
- [ ] Configure CORS if needed
- [ ] Set up application monitoring
- [ ] Create deployment documentation

### Phase 8: Documentation

#### 8.1 User Documentation
- [ ] Create README.md with:
  - Project description
  - Features list
  - Setup instructions
  - Configuration guide
- [ ] Document how to obtain Amazon SP-API credentials
- [ ] Create user guide for Setup page
- [ ] Create user guide for Inventory page

#### 8.2 Developer Documentation
- [ ] Document code architecture
- [ ] Add XML comments to public APIs
- [ ] Create contribution guidelines
- [ ] Document deployment process
- [ ] Add troubleshooting guide

## Data Models

### AmazonCredentials
```csharp
public class AmazonCredentials
{
    public string ClientId { get; set; }
    public string ClientSecret { get; set; }
    public string RefreshToken { get; set; }
    public string SellerId { get; set; }
    public string MarketplaceId { get; set; }
    public string Region { get; set; } // e.g., "us-east-1"
}
```

### ProductInventory
```csharp
public class ProductInventory
{
    public string Sku { get; set; }
    public string Asin { get; set; }
    public string Fnsku { get; set; }
    public string ProductName { get; set; }
    public int AvailableQuantity { get; set; }
    public int InboundQuantity { get; set; }
    public int ReservedQuantity { get; set; }
    public string Condition { get; set; }
    public DateTime LastUpdated { get; set; }
}
```

### InventorySnapshot
```csharp
public class InventorySnapshot
{
    public Guid SnapshotId { get; set; }
    public DateTime SnapshotDate { get; set; }
    public List<ProductInventory> Products { get; set; }
    public int TotalProducts { get; set; }
    public string SellerId { get; set; }
}
```

### SnapshotMetadata
```csharp
public class SnapshotMetadata
{
    public Guid SnapshotId { get; set; }
    public DateTime SnapshotDate { get; set; }
    public int ProductCount { get; set; }
    public string FileName { get; set; }
}
```

## Amazon SP-API Integration

### Required API Endpoints
1. **FBA Inventory API** - `GET /fba/inventory/v1/summaries`
2. **LWA Token Exchange** - For authentication

### Authentication Flow
1. User provides credentials in Setup page
2. Application exchanges refresh token for access token
3. Access token used for API calls (valid for 1 hour)
4. Automatic token refresh when expired

### API Rate Limits
- FBA Inventory: 2 requests per second
- Implement exponential backoff for rate limit errors

## Security Considerations

### Credential Storage
- Encrypt credentials using Data Protection API (.NET)
- Store encrypted data in secure location
- Never log sensitive credentials
- Use Azure Key Vault in production (future enhancement)

### API Security
- Validate all API responses
- Implement request signing for SP-API
- Use HTTPS for all communications
- Implement CSRF protection

### Application Security
- Enable authentication/authorization (future phase)
- Implement secure headers
- Validate all user inputs
- Sanitize data before display

## Performance Considerations

### Data Loading
- Implement lazy loading for large datasets
- Use pagination for inventory display (50-100 items per page)
- Cache snapshot metadata in memory
- Implement background refresh for inventory

### File Storage
- Use efficient JSON serialization
- Implement file compression for old snapshots
- Create archive strategy for old data (>90 days)

## Future Enhancements (Post-MVP)

### Phase 9: Advanced Features
- [ ] Chart visualizations for inventory trends
- [ ] Low stock alerts and notifications
- [ ] Export to Excel/CSV functionality
- [ ] Multi-marketplace support
- [ ] Inventory comparison between snapshots
- [ ] Automated scheduled refreshes
- [ ] Email reports
- [ ] Product performance metrics
- [ ] Cost and profitability tracking

### Phase 10: Enterprise Features
- [ ] Multi-user support with authentication
- [ ] Role-based access control
- [ ] Audit logging
- [ ] Database migration (from files to SQL)
- [ ] API rate limit dashboard
- [ ] Advanced filtering and search
- [ ] Custom dashboard widgets

## Development Timeline Estimates

### Sprint 1 (Week 1)
- Phase 1: Foundation & Setup

### Sprint 2 (Week 2)
- Phase 2: Amazon API Integration

### Sprint 3 (Week 3)
- Phase 3: Inventory Page & Visualization

### Sprint 4 (Week 4)
- Phase 4: UI/UX Enhancements
- Phase 5: Error Handling & Validation

### Sprint 5 (Week 5)
- Phase 6: Testing

### Sprint 6 (Week 6)
- Phase 7: Azure Deployment
- Phase 8: Documentation

## Success Criteria

### MVP Success Criteria
- [ ] Users can configure Amazon SP-API credentials
- [ ] Credentials persist across application restarts
- [ ] Application successfully retrieves inventory from Amazon
- [ ] Inventory data is persisted as dated snapshots
- [ ] Users can view current inventory in a grid
- [ ] Users can select and view historical snapshots
- [ ] Refresh button creates new snapshots
- [ ] Application is responsive and uses Bootstrap 5
- [ ] Application is deployed to Azure Web App
- [ ] Basic error handling is in place

## Dependencies

### NuGet Packages Required
```xml
<!-- Amazon SP-API -->
<PackageReference Include="FikaAmazonAPI" Version="4.x.x" />
<!-- Or official Amazon.SellingPartnerAPI if available -->

<!-- JSON Serialization -->
<PackageReference Include="System.Text.Json" Version="9.x.x" />

<!-- Logging -->
<PackageReference Include="Serilog.AspNetCore" Version="8.x.x" />
<PackageReference Include="Serilog.Sinks.File" Version="5.x.x" />

<!-- Data Protection -->
<PackageReference Include="Microsoft.AspNetCore.DataProtection" Version="9.x.x" />

<!-- Testing -->
<PackageReference Include="xunit" Version="2.x.x" />
<PackageReference Include="Moq" Version="4.x.x" />
<PackageReference Include="bunit" Version="1.x.x" />
```

## Risks and Mitigations

### Risk 1: Amazon API Changes
**Mitigation**: Use official SDK, implement version checking, monitor Amazon SP-API announcements

### Risk 2: Rate Limiting
**Mitigation**: Implement proper rate limiting, queue requests, provide user feedback

### Risk 3: Data Loss
**Mitigation**: Implement backup strategy, validate writes, use transactional file operations

### Risk 4: Azure Storage Limitations
**Mitigation**: Use Azure Blob Storage for data files, implement cleanup policies

### Risk 5: Credential Security
**Mitigation**: Use encryption, implement Azure Key Vault, follow security best practices

## Monitoring and Maintenance

### Application Monitoring
- Azure Application Insights for telemetry
- Error tracking and alerts
- Performance monitoring
- User activity tracking

### Maintenance Tasks
- Weekly dependency updates
- Monthly security reviews
- Quarterly performance optimization
- Regular backup verification

## Conclusion

This project plan provides a comprehensive roadmap for building the Amazon Seller Central Dashboard. The phased approach ensures incremental delivery of value while maintaining code quality and security. The MVP focuses on core functionality (Setup and Inventory) with a clear path for future enhancements.

**Next Steps**:
1. Review and approve project plan
2. Initialize Blazor project structure
3. Begin Phase 1 implementation
4. Set up development environment
5. Create initial commit and push to repository
