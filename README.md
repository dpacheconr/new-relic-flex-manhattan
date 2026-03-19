# ⚠️ This Repository Has Been Retired

> **This repository has been moved to the official New Relic Flex examples.**
>
> Please use the example at: **[newrelic/nri-flex — examples/manhattan-associates](https://github.com/newrelic/nri-flex/tree/master/examples/manhattan-associates)**
>
> This repo is archived and no longer maintained.

---

## New Relic Flex Integration Template for Manhattan Associates

> **⚠️ Important**: This is an **example template** for integrating New Relic Flex with Manhattan Associates systems. The configuration provided here is for demonstration purposes and must be customized for your specific Manhattan Active® environment and API endpoints.

## Overview

This repository contains a New Relic Flex integration template for monitoring Manhattan Associates WMS/OMS systems. The integration demonstrates how to:

- Authenticate with Manhattan Active® APIs using OAuth 2.0
- Collect data from Manhattan REST endpoints
- Transform and forward data to New Relic for monitoring and observability

## Important Notes

🔧 **Template Configuration**: The included `manhattan.yaml` file contains placeholder values and example API endpoints. You **must** customize these for your specific Manhattan environment.

📚 **Official Documentation**: For accurate API endpoints, authentication methods, and integration patterns, always refer to the official [Manhattan Associates Developer Documentation](https://developer.manh.com/docs/).

🏢 **Manhattan Customers**: Access environment-specific documentation and API references through your [Manhattan customer portal](https://developer.manh.com/docs/access-solution-content/).

## Prerequisites

- New Relic Infrastructure agent installed
- Python 3.x installed on the target system
- Access to Manhattan Associates API endpoints
- Valid authentication credentials for Manhattan system

## Configuration

### 1. Encrypt Authentication Credentials

Use the New Relic Flex encryption feature to securely store your credentials:

```bash
/opt/newrelic-infra/newrelic-integrations/bin/nri-flex -encrypt_pass 'username=<YOUR_USERNAME>,password=<YOUR_PASSWORD>,authorization=<YOUR_AUTH_HEADER>' -pass_phrase 'YourSecretPhrase'
```

### 2. Customize Configuration Files

> **🔍 Before proceeding**: Review [Manhattan Active® API documentation](https://developer.manh.com/docs/how-to/rest-api/) to identify the correct API endpoints and authentication requirements for your environment.

1. **Customize `manhattan.yaml`:**
   - Replace `<unique_id>` in URLs with your actual Manhattan environment identifier
   - Update `status_url` with your specific API endpoint path (refer to Manhattan API documentation)
   - Replace `<==YOUR ENCRYPTED LOGIN INFO from the command below==>` with the encrypted output from step 1
   - Update the `token_script_location` variable to point to your `app.py` file location
   - Update `Organization` header with your organization code
   - Modify API payloads and parameters according to your business requirements

2. **Deploy `app.py`:**
   - Copy `app.py` to a location accessible by the New Relic Infrastructure agent
   - Update the `token_script_location` path in `manhattan.yaml` accordingly
   - Ensure the script has appropriate execute permissions

### 3. Test the Configuration

Test your configuration before deploying:

```bash
/opt/newrelic-infra/newrelic-integrations/bin/nri-flex -verbose -pretty -config_path /path/to/manhattan.yaml
```

### 4. Deploy to Production

Copy your `manhattan.yaml` configuration to the New Relic integrations directory and restart the agent:

```bash
sudo cp manhattan.yaml /etc/newrelic-infra/integrations.d/
sudo systemctl restart newrelic-infra
```

## What This Integration Template Demonstrates

This template shows examples of:

- **OAuth Authentication**: How to obtain and use access tokens for Manhattan Active® APIs
- **API Data Collection**: Sample API calls to retrieve system data
- **Data Transformation**: Processing API responses for New Relic consumption
- **Error Handling**: Basic retry and error management patterns

> **Note**: The specific endpoints and data structures shown are examples. Your actual implementation will depend on your Manhattan Active® solution and business requirements.

## Files Description

- `manhattan.yaml`: **Template** Flex configuration file with example API calls and placeholder values
- `app.py`: Python script for OAuth token acquisition (compatible with Manhattan Active® OAuth 2.0)

## Customization Requirements

Before using this template, you **must** customize the following:

### API Endpoints
- Replace placeholder URLs with your actual Manhattan Active® environment URLs
- Update API paths to match your specific Manhattan Active® solution (Omni, Supply Chain, etc.)
- Modify request payloads based on your data requirements

### Authentication
- Configure OAuth client credentials through your Manhattan administrator
- Update organization codes and headers specific to your environment
- Ensure proper API permissions are granted for your use case

### Data Mapping
- Adjust field mappings to match your Manhattan data schema
- Customize event types and metric names for your monitoring needs
- Configure appropriate data retention and sampling rates

## Troubleshooting

1. **Authentication Issues**: 
   - Verify your encrypted credentials and OAuth client configuration
   - Ensure the Python script has execute permissions
   - Check that your OAuth client has the necessary API permissions
   
2. **Connection Issues**: 
   - Verify network connectivity to Manhattan endpoints
   - Confirm your environment URLs are correct
   - Check firewall and proxy configurations
   
3. **API Issues**:
   - Verify API endpoints exist in your Manhattan environment
   - Check API permissions and rate limits
   - Review Manhattan Active® API documentation for endpoint-specific requirements
   
4. **Permission Issues**: 
   - Ensure the New Relic Infrastructure agent has permission to execute the Python script
   - Verify file permissions on configuration files
   - Check system-level access to required directories

## Security Notes

- **Always use encrypted credentials** with Flex - never store plaintext passwords
- **Implement proper file permissions** on configuration files (600 or 640)

## Manhattan Active® Platform Resources

For comprehensive information about Manhattan Active® APIs and integration patterns:

- **[Manhattan Developer Hub](https://developer.manh.com/)** - Main developer portal
- **[REST API Documentation](https://developer.manh.com/docs/how-to/rest-api/)** - API calling guide and authentication
- **[Integration Patterns](https://developer.manh.com/docs/concept-guides/enterprise-integration/)** - Sync vs async integration guidance
- **[OAuth Configuration](https://developer.manh.com/docs/how-to/managing-oauth-clients/)** - OAuth client setup and management
- **[Customer Access](https://developer.manh.com/docs/access-solution-content/)** - Environment-specific documentation for customers

## Support and Contributions

### New Relic Support
For issues related to New Relic Flex:
- [New Relic Flex Documentation](https://docs.newrelic.com/docs/infrastructure/host-integrations/host-integrations-list/flex-integration-tool-build-your-own-integration/)
- [New Relic Community Forum](https://discuss.newrelic.com/)

### Manhattan Support
For Manhattan Active® API questions:
- Consult your Manhattan system documentation
- Contact your Manhattan support team
- Review the [Manhattan Developer Hub](https://developer.manh.com/)

## Disclaimer

This template is provided as-is for educational and integration purposes. It is not officially supported by Manhattan Associates or New Relic. Users are responsible for:

- Validating the integration against their specific Manhattan environment
- Ensuring compliance with their organization's security policies
- Testing thoroughly before deploying to production
- Maintaining and updating the integration as needed

Always refer to official Manhattan Associates documentation for the most current API specifications and best practices.
