# Maintenance Request System

## Overview
Added a comprehensive maintenance request management system to the Smart Contract-based Rental Agreements platform. This independent feature allows tenants to submit maintenance requests and landlords to track, approve, and manage these requests with cost estimation and contractor assignment capabilities.

## Technical Implementation

### New Data Structures
- **maintenance-requests map**: Stores all maintenance request data with unique IDs
- **priority levels**: low, medium, high, urgent
- **status tracking**: pending, approved, in-progress, completed, rejected
- **cost management**: estimated and actual costs with contractor assignment

### Key Functions Added
- **submit-maintenance-request**: Tenants can submit requests with description and priority
- **update-maintenance-status**: Landlords can change status and assign contractors  
- **complete-maintenance-request**: Landlords/contractors can mark requests complete with actual costs
- **get-maintenance-request**: Retrieve specific request details
- **get-maintenance-cost-estimate**: Get cost estimates for requests

### New Error Constants
- ERR_INVALID_MAINTENANCE_STATUS (u118)
- ERR_MAINTENANCE_NOT_FOUND (u119)  
- ERR_MAINTENANCE_ALREADY_COMPLETED (u120)

## Testing & Validation
- ✅ Contract passes clarinet check
- ✅ All npm tests successful  
- ✅ CI/CD pipeline configured
- ✅ Clarity v3 compliant with proper error handling