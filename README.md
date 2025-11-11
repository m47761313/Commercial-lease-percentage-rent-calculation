# Commercial Lease Percentage Rent Calculation

A blockchain-based retail property platform for calculating tenant sales-based rent, auditing revenue reports, and managing breakpoint adjustments in commercial real estate.

## Overview

Percentage rent is a common component of retail lease agreements where landlords receive additional rent based on a percentage of the tenant's gross sales once a specified sales threshold (breakpoint) is reached. This smart contract system provides transparent, immutable tracking of tenant sales, percentage rent calculations, revenue audits, and breakpoint management.

## Features

### Tenant Sales Tracking
- Record and verify tenant gross sales by period
- Maintain comprehensive sales history
- Support monthly, quarterly, and annual reporting periods
- Track sales adjustments and corrections

### Percentage Rent Calculation
- Calculate percentage rent based on sales thresholds
- Support natural and artificial breakpoint configurations
- Apply percentage rates automatically when breakpoints are exceeded
- Handle multiple rent tiers and graduated percentages

### Revenue Report Auditing
- Submit and verify tenant revenue reports
- Track audit status and findings
- Document discrepancies and adjustments
- Maintain audit trail for compliance

### Breakpoint Management
- Configure and update sales breakpoints
- Track breakpoint achievement status
- Support annual breakpoint adjustments
- Calculate natural breakpoints from base rent

### Payment Coordination
- Track percentage rent payment obligations
- Record payment status and history
- Calculate outstanding balances
- Support payment dispute resolution

## Contract Architecture

### Data Structures

**Leases**: Stores commercial lease information including tenant details, percentage rates, breakpoints, base rent, and lease terms.

**Sales Reports**: Records tenant gross sales by reporting period with verification status, submission timestamps, and audit flags.

**Percentage Rent Payments**: Tracks calculated percentage rent amounts, payment status, due dates, and payment records.

**Audits**: Maintains revenue audit records including audit findings, adjustments, and compliance status.

**Breakpoint Adjustments**: Documents breakpoint modifications including adjustment reasons and effective dates.

## Smart Contract Functions

### Administrative Functions
- `create-lease`: Register new retail lease agreements
- `update-lease-terms`: Modify lease percentage rates and breakpoints
- `terminate-lease`: End lease agreements

### Sales Reporting
- `submit-sales-report`: Submit tenant sales data
- `verify-sales-report`: Verify and approve sales submissions
- `adjust-sales-report`: Make corrections to reported sales

### Percentage Rent Management
- `calculate-percentage-rent`: Compute percentage rent based on sales
- `record-percentage-payment`: Log percentage rent payments
- `get-outstanding-balance`: Check payment obligations

### Audit Functions
- `initiate-audit`: Start revenue audits
- `record-audit-finding`: Document audit results
- `resolve-audit`: Complete audit process

### Breakpoint Administration
- `update-breakpoint`: Adjust sales thresholds
- `calculate-natural-breakpoint`: Compute natural breakpoints
- `apply-annual-adjustment`: Update breakpoints annually

### Read-Only Functions
- `get-lease-details`: Retrieve lease information
- `get-sales-history`: Access tenant sales records
- `get-payment-history`: Review percentage rent payments
- `get-audit-status`: Check audit information
- `calculate-rent-due`: Compute current rent obligations

## Technical Specifications

- **Blockchain**: Stacks blockchain using Clarity smart contracts
- **Language**: Clarity (version 2.0+)
- **Architecture**: Decentralized application with on-chain data storage
- **Access Control**: Role-based permissions for landlords, tenants, and auditors
- **Precision**: Integer arithmetic with basis point calculations

## Error Codes

- `u200`: Unauthorized access
- `u201`: Lease not found
- `u202`: Lease already exists
- `u203`: Invalid lease terms
- `u204`: Sales report not found
- `u205`: Invalid sales amount
- `u206`: Report already verified
- `u207`: Payment not found
- `u208`: Insufficient payment amount
- `u209`: Audit not found
- `u210`: Invalid audit status
- `u211`: Breakpoint calculation error

## Security Considerations

- Only authorized landlords can create and modify leases
- Tenants can submit sales reports for their own leases
- Auditors require proper authorization to verify reports
- All calculations use immutable audit trails
- Payment records are permanently stored
- Breakpoint adjustments require landlord approval

## Use Cases

1. **Shopping Mall Management**: Track percentage rent for multiple retail tenants
2. **Outlet Centers**: Calculate rent based on tenant sales performance
3. **Street Retail**: Manage individual store lease agreements
4. **Restaurant Leases**: Monitor food service revenue sharing
5. **Property Management Firms**: Centralized percentage rent administration
6. **Real Estate Investment Trusts**: Portfolio-wide rent tracking

## Calculation Methods

### Natural Breakpoint
```
Natural Breakpoint = Base Rent ÷ Percentage Rate
```

### Percentage Rent
```
If Gross Sales > Breakpoint:
  Percentage Rent = (Gross Sales - Breakpoint) × Percentage Rate
Else:
  Percentage Rent = 0
```

### Total Rent
```
Total Rent = Base Rent + Percentage Rent
```

## Compliance

This system supports compliance with:
- Commercial Lease Agreements
- Retail Lease Industry Standards
- Financial Reporting Requirements
- Audit and Accounting Regulations
- Real Estate Management Best Practices

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for contract deployment
- Basic understanding of Clarity smart contracts
- Commercial real estate lease agreements

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Commercial-lease-percentage-rent-calculation

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Deployment

```bash
# Deploy to devnet
clarinet integrate

# Deploy to testnet/mainnet
clarinet deploy --testnet
```

## Testing

The contract includes comprehensive test coverage for:
- Lease creation and term management
- Sales report submission and verification
- Percentage rent calculations across scenarios
- Breakpoint management and adjustments
- Payment tracking and reconciliation
- Audit workflow and findings

## Configuration Examples

### Example Lease Terms
- **Base Rent**: $10,000/month
- **Percentage Rate**: 6%
- **Natural Breakpoint**: $2,000,000 annual sales
- **Reporting Period**: Monthly with annual reconciliation

### Example Calculation
- **Annual Gross Sales**: $2,500,000
- **Natural Breakpoint**: $2,000,000
- **Excess Sales**: $500,000
- **Percentage Rent**: $500,000 × 6% = $30,000
- **Total Annual Rent**: $120,000 + $30,000 = $150,000

## Future Enhancements

- Integration with point-of-sale systems for automated reporting
- Multi-tier percentage rate structures
- CPI-adjusted breakpoint calculations
- Automated payment processing integration
- Advanced analytics and forecasting
- Mobile app for tenant sales submission
- Integration with property management software

## Contributing

Contributions are welcome! Please follow standard Git workflow:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For questions, issues, or support:
- Open an issue in the repository
- Contact the development team
- Review documentation and examples

## Disclaimer

This smart contract system is provided for commercial lease management. Users must ensure compliance with all applicable lease agreements, local regulations, and accounting standards. The contract creators assume no liability for calculation errors or improper use.
