This guide covers setting up an API Role & Client in Jamf Pro, managing access tokens and adding patch management/software titles to your Jamf Pro instance.

## Creating an API Role & Client
To utilize Patcher with Jamf Pro, you need to create an API Role and Client first. Reference the [Jamf Pro Documentation](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/API_Roles_and_Clients.html) or follow the steps below.

### API Role & Privileges
Before creating an API client, you must establish an API role with the necessary privileges:
1. Navigate to **Settings** in the Jamf Pro sidebar. 
2. Under **System**, select **API Roles and Clients**.
3. Switch to the **API Roles** tab. 
4. Click **New** to create a new role. 
5. Provide a meaningful display name for the API role (e.g., "Patch Reports Access"). 
6. In the **Jamf Pro API Role privileges** field, type the following privileges required for use with Patcher:
    - Read Patch Management Software Titles
    - Read Patch Policies
    - Read Mobile Devices
    - Read Mobile Device Inventory Collection
    - Read Mobile Device Applications
    - Read API Integrations
    - Read API Roles
    - Read Patch Management Settings
7. Click **Save** to create the role.

### API Client
Once your API role is ready, proceed to create an API client:
1. Follow steps 1-2 from above to navigate back to the **API Roles and Clients** section if not already there. 
2. Click on the **API Clients** tab. 
3. Select **New** to initiate a new API client creation. 
4. Assign a clear and descriptive display name for the API client (e.g., "Patcher Client").
5. In the **API Roles** field, assign the previously created API role to this client. 
6. Define the **Access Token Lifetime**. This defines how long each token remains valid. See [Access Token Lifetime](#access-token-lifetime) below for more information.
7. Enable the API client by clicking **Enable API Client**. 
8. Click **Save**. 
9. Record the **Client ID** value for safe-keeping.

### Generating a Client Secret
> [!IMPORTANT]
> Record the generated client secret immediately and securely; it is shown **only once** and is essential for your authenticating API calls. 
1. Within Jamf Pro, go to the previously created API client's details page. 
2. Click **Generate Client Secret** to create a new secret. 
3. Confirm the action in the dialog box by selecting **Create Secret**. 
4. The client secret will now be displayed. 

## Access Token Lifetime
When defining the access token lifetime, it is recommended to use longer durations such as 1 month, 3 months, or 6 months, depending on your organization's security standards. Longer durations reduce the frequency of token regeneration, thereby decreasing administrative overhead. However, ensure that the chosen duration aligns with your organization's security policies.

### Token Generation
If longer durations for access tokens do not fit the security standards of your organization, you can use the bash script below to generate a new token periodically. Alternatively, Patcher can now handle refreshing AccessToken's on your behalf. For more details, reference the [Client Credentials Authorization Recipe](https://developer.jamf.com/jamf-pro/recipes/client-credentials-authorization) Jamf Developer documentation.
> [!NOTE]
> Uncomment the last line if saving the script locally. Executing the command from the Patcher directory will automatically write the token to the `.env` file. Otherwise, manually copy and paste the token value into the `.env` file.
```shell
#!/bin/bash

url="https://yourserver.jamfcloud.com"
client_id="your-jamf-api-client-id"
client_secret="your-jamf-api-client-secret"

response=$(curl --silent --location --request POST "${url}/api/oauth/token" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "client_id=${client_id}" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_secret=${client_secret}")
token=$(echo "$response" | plutil -extract access_token raw -)
echo "$token"

# Uncomment line below if saving script locally and running within Patcher directory
# sed -i '' "s/^TOKEN=.*/TOKEN=$new_token_value/" ".env"
```

You can now pass the Client ID, Client Secret, and Token values when prompted by the setup assistant. The Jamf URL, client ID, client secret, and access token are all saved to keychain and can be modified if necessary. 

## Adding Patch Management/Software Titles
When utilizing the Patcher tool with Jamf Pro, it's crucial to understand that the tool exclusively pulls data from configured patch management titles. As it relies on the Jamf Pro API, patch data of software titles not available in the [Patch Management Software Titles](https://learn.jamf.com/en-US/bundle/jamf-app-catalog/page/Patch_Management_Software_Titles.html) list in Jamf App Catalog or Title Editor will not be exported. Therefore, ensure that all necessary software titles are properly configured within Jamf Pro to ensure accurate and comprehensive patch management. 

Refer to [Configuring a Patch Management Software Title](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/Configuring_a_Patch_Management_Software_Title.html) in the Jamf Pro Documentation for instructions on setting up software titles for patch management purposes. 