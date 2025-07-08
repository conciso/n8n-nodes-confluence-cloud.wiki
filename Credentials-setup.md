# Confluence Cloud API Credentials

Step-by-step guide to set up authentication for the Confluence Cloud Node.

## 📋 Prerequisites

- Confluence Cloud account
- Admin permissions or ability to create API tokens

## 🔑 Create API Token (Recommended)

### Step 1: Generate API Token
1. Go to [Atlassian Account Settings](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click **"Create API token"**
3. Give it a label: `n8n-confluence-integration`
4. Copy the generated token (⚠️ only visible once!)

### Step 2: Configure in n8n
1. In n8n: **Credentials** → **Add credential** → **Confluence Cloud API**
2. Fill in:
   - **Domain**: `https://your-company.atlassian.net`
   - **Email**: Your Atlassian account email
   - **API Token**: Paste the copied token

### Step 3: Test Connection
- Click **"Test"** to verify the connection
- ✅ On success: Credentials are ready to use

## 🔧 Troubleshooting

### ❌ "Unauthorized" Error
- **Cause**: Invalid credentials
- **Solution**: 
  - Verify email address matches your Atlassian account
  - Regenerate API token
  - Check domain format includes `https://`

### ❌ "Forbidden" Error
- **Cause**: Missing permissions
- **Solution**:
  - Verify Confluence access permissions
  - Request space permissions from admin
  - Check account status

### ❌ "Not Found" Error
- **Cause**: Wrong domain or API version
- **Solution**:
  - Double-check domain URL
  - Ensure using Confluence Cloud (not Server)
  - Check network connectivity

## 🔒 Security Best Practices

- ✅ Use API tokens instead of passwords
- ✅ Rotate tokens regularly (every 90 days recommended)
- ✅ Use dedicated service accounts for automation
- ✅ Grant minimal required permissions only

## 💡 Advanced Configuration

### API Rate Limits
- Standard: 300 requests/minute
- On exceeded: Automatic retry with backoff
- Optimization: Use batch operations when possible

### Legacy Basic Auth
Available for older setups, but API tokens are strongly recommended for security.

## 🌐 Multiple Instances

You can configure multiple Confluence instances:
1. Create separate credentials for each domain
2. Use descriptive names: `Confluence-Production`, `Confluence-Staging`
3. Select appropriate credentials in each workflow node